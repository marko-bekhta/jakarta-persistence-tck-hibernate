/*
 * SPDX-License-Identifier: Apache-2.0
 * Copyright Red Hat Inc. and Hibernate Authors
 */

@Library('hibernate-jenkins-pipeline-helpers') _

def withMavenWorkspace(Closure body) {
    def actualJdk = 'OpenJDK 25 Latest'
    withMaven(jdk: actualJdk, maven: 'Apache Maven 3.9',
            mavenLocalRepo: env.WORKSPACE_TMP + '/.m2repository',
            options: [
                    // Artifacts are not needed and take up disk space
                    artifactsPublisher(disabled: true),
                    // stdout/stderr for successful tests is not needed and takes up disk space
                    // we archive test results and stdout/stderr as part of the build scan anyway,
                    // see https://develocity.commonhaus.dev/scans?search.rootProjectNames=Hibernate%20Search
                    junitPublisher(disabled: true)
            ]) {
        script {
            configFileProvider([configFile(fileId: 'job-configuration.yaml', variable: 'CONFIG_FILE')]) {
                def configData = readYaml file: env.CONFIG_FILE

                def develocityMainCredentialsId = configData.develocity.credentials.main
                def develocityBaseUrl = configData.develocity.url
                env.DEVELOCITY_BASE_URL = develocityBaseUrl
                withCredentials([string(credentialsId: develocityMainCredentialsId, variable: 'DEVELOCITY_ACCESS_KEY')]) {
                    withGradle {
                        // withDevelocity, actually: https://plugins.jenkins.io/gradle/#plugin-content-capturing-build-scans-from-jenkins-pipeline
                        body()
                    }
                }
            }
        }
    }
}

String normalize(String string) {
    return string.replaceAll('[^\\w]', '_')
}

// env is shared between parallel executions,
// so if we want a variable that is local to a given execution branch,
// we have to qualify its name to avoid conflicts...
String qualify(String radical) {
    return '_' + normalize(env.DEPENDENCY_UPDATE_NAME) + '_' + radical
}

pipeline {
    agent none
    triggers {
        // Run at least once per week, in case of snapshot updates.
        cron '@weekly'
    }
    parameters {
        // choice parameter doesn't have a default, but the first value should be treated as a default, if it wasn't specified manually.
        // Make sure tp update axis and settings() when adding new choice parameter.
        string(name: 'ORM_REPOSITORY', defaultValue: '', description: 'Git URL to Hibernate ORM repository. If provided, Hibernate ORM will be built locally. Works only in pair with ORM_BRANCH. Provide an http repository URL rather than an ssh one.')
        string(name: 'ORM_BRANCH', defaultValue: '', description: 'Hibernate ORM branch to build from. If provided, Hibernate ORM will be built locally. Works only in pair with ORM_REPOSITORY. Either a pull request ID or a branch name should be provided, but not both at the same time. Use branch if you want to build from a fork repository.')
        string(name: 'ORM_PULL_REQUEST_ID', defaultValue: '', description: 'Hibernate ORM pull request id to build from. If provided, Hibernate ORM will be built locally. Works only in pair with ORM_REPOSITORY. Either a pull request ID or a branch name should be provided, but not both at the same time.')
        string(name: 'ORM_VERSION', defaultValue: '', description: 'Version of Hibernate ORM to run the TCK with.')
    }
    options {
        buildDiscarder logRotator(daysToKeepStr: '10', numToKeepStr: '3')
        disableConcurrentBuilds(abortPrevious: true)
        overrideIndexTriggers(false)
    }
    environment {
        TESTCONTAINERS_REUSE_ENABLE = 'true'
    }
    stages {
        // This allows testing the original (unpatched) artifacts,
        // while patching tests where necessary.
        // Especially important when testing the compatibility
        // of published artifacts with different versions of dependencies.
        stage('Pre-build Hibernate ORM original code') {
            agent {
                label 'Worker&&Containers'
            }
            post {
                cleanup {
                    dir('hibernate-orm-local-copy') {
                        deleteDir()
                    }
                }
            }
            when {
                beforeAgent true
                expression {
                    return params.ORM_REPOSITORY?.trim() || params.ORM_BRANCH?.trim() || params.ORM_PULL_REQUEST_ID?.trim()
                }
            }
            tools {
                jdk 'OpenJDK 25 Latest'
            }
            steps {
                script {
                    if (params.ORM_BRANCH?.trim() && params.ORM_PULL_REQUEST_ID?.trim()) {
                        error "Both ORM_BRANCH and ORM_PULL_REQUEST_ID are provided. Use only one of these parameters."
                    }
                    if (!params.ORM_REPOSITORY?.trim() || !(params.ORM_BRANCH?.trim() || params.ORM_PULL_REQUEST_ID?.trim())) {
                        error "Both ORM_REPOSITORY and either ORM_BRANCH or ORM_PULL_REQUEST_ID must be not blank if a local build of Hibernate ORM is required. Repository: [${params.ORM_REPOSITORY}], branch: [${params.ORM_BRANCH}, pull request: [${params.ORM_PULL_REQUEST_ID}]]."
                    }
                }
                script {
                    dir('hibernate-orm-local-copy') {
                        // We may get either an http or an ssh repository URLs.
                        // Since this job can work correctly only with an http URL we will try to adapt the ssh url if we spot one:
                        def repositoryUrl = params.ORM_REPOSITORY ==~ /^git@github\.com:.+$/ ? params.ORM_REPOSITORY.replace("git@github.com:", "https://github.com/") : params.ORM_REPOSITORY
                        if (params.ORM_BRANCH?.trim()) {
                            sh "git clone ${repositoryUrl} --depth 1 --branch ${params.ORM_BRANCH} --single-branch ."
                        } else {
                            sh "git clone ${repositoryUrl} --depth 1 --single-branch ."
                            sh "git fetch origin pull/${params.ORM_PULL_REQUEST_ID}/head:orm-branch-to-build"
                            sh "git switch orm-branch-to-build"
                        }

                        sh "./gradlew publishToMavenLocal -x test -Dmaven.repo.local=${env.WORKSPACE_TMP}/.m2repository"
                    }
                    dir(env.WORKSPACE_TMP + '/.m2repository') {
                        stash name: 'orm-local-build-result', includes: "org/hibernate/orm/**"
                    }
                }
            }
        }
        stage('Run Jakarta TCK') {
            stages {
                stage('Build') {
                    agent {
                        label 'Worker&&Containers'
                    }
                    stages {
                        stage('Init') {
                            steps {
                                dir(env.WORKSPACE_TMP + '/.m2repository') {
                                    script{
                                        try {
                                            unstash name: 'orm-local-build-result'
                                        } catch (e) {
                                            echo 'Hibernate ORM was not built, ignoring unstash of snapshot ORM jars'
                                        }
                                    }
                                }
                            }
                        }
                        stage('Test') {
                            options {
                                timeout(time: 1, unit: 'HOURS')
                            }
                            steps {
                                script {
                                    def ADDITIONAL_MAVEN_ARGS = "";
                                    if (params.ORM_VERSION?.trim()) {
                                        ADDITIONAL_MAVEN_ARGS = " -Dversion.hibernate.orm=${params.ORM_VERSION?.trim()}"
                                    }
                                    withMavenWorkspace {
                                        sh "mvn clean verify -U ${ADDITIONAL_MAVEN_ARGS}"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    post {
        always {
            notifyBuildResult maintainers: 'marko@hibernate.org'
        }
    }
}
