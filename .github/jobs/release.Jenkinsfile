@Library('c8y-common-steps') _

VERSIONS = [:]

pipeline {
  agent {
    kubernetes {
      defaultContainer 'java'
      yamlFile '.github/jobs/release-pod.yaml'
    }
  }
  options {
    // held until the next development version is pushed, so that nothing else moves the branch meanwhile
    lock(resource: "dependencies-release-${env.BRANCH_NAME}")
    timeout(time: 1, unit: 'HOURS')
    disableConcurrentBuilds()
  }
  environment {
    MVN_SETTINGS = credentials('maven-settings')
    GIT_CREDENTIALS = credentials('Cumulocity-jenkins-ghec')
  }
  stages {
    stage('Prepare') {
      steps {
        // the checkout happened before the lock was taken, the branch may have moved since
        sh 'git fetch origin "$BRANCH_NAME" && git reset --hard FETCH_HEAD'
        script {
          VERSIONS.current = sh(returnStdout: true,
              script: '.github/scripts/mvn.sh --non-recursive --quiet exec:exec --define \'exec.executable=echo\' --define \'exec.args=${revision}\''
          ).trim()
          VERSIONS.next = nextReleaseVersionOf(VERSIONS.current)
        }
        echo "Releasing version ${VERSIONS.current} and updating to next development version ${VERSIONS.next}"
      }
    }
    stage('Build release') {
      steps {
        echo "Updating to next release version: ${VERSIONS.current}"
        sh ".github/scripts/mvn.sh --non-recursive versions:set-property --define 'property=changelist' --define 'newVersion='"
        sh "git add . && git commit -m \"chore(release): updated release version to ${VERSIONS.current}\""
        sh "git tag -am 'Release ${VERSIONS.current}' dependencies-${VERSIONS.current}"

        echo "Publishing artifacts of next release version: ${VERSIONS.current}"
        sh ".github/scripts/mvn.sh clean deploy"
      }
    }
    stage('Build next snapshot') {
      steps {
        echo "Updating to next snapshot version: ${VERSIONS.next}"
        sh ".github/scripts/mvn.sh --non-recursive versions:set-property --define 'property=revision' --define 'newVersion=${VERSIONS.next}'"
        sh ".github/scripts/mvn.sh --non-recursive versions:set-property --define 'property=changelist' --define 'newVersion=-SNAPSHOT'"
        sh "git add . && git commit -m \"chore(release): updated development version to ${VERSIONS.next}\""

        echo "Publishing artifacts of next snapshot version: ${VERSIONS.next}"
        sh ".github/scripts/mvn.sh clean deploy"
      }
    }
    stage('Finish') {
      steps {
        echo "Publishing changes to git"
        // people can merge during the release, the push would be rejected without their commits
        sh 'git fetch origin "$BRANCH_NAME" && git merge --no-edit FETCH_HEAD'
        sh "git push --follow-tags https://${GIT_CREDENTIALS}@github.com/Cumulocity-IoT/cumulocity-dependencies.git ${BRANCH_NAME}"
      }
    }
  }
}

def nextReleaseVersionOf(revision) {
  String[] versions = revision.split('\\.')
  int major = Integer.parseInt(versions[0])
  int minor = Integer.parseInt(versions[1])
  int maintenance = Integer.parseInt(versions[2])
  if (env.BRANCH_NAME.startsWith("release/")) {
    return "${major}.${minor}.${maintenance + 1}".toString()
  } else {
    return "${major}.${minor + 1}.${maintenance}".toString()
  }
}
