pipeline {
	
	agent any
	environment {
		dockerHome = tool 'myDocker'
		mavenHome = tool 'myMaven'
		PATH = "${dockerHome}/bin:${mavenHome}/bin:${env.PATH}"

		// Define environment variables here
	}
	stages {
		stage('Checkout') {
			steps {
					sh "mvn clean compile -DskipTests"
					sh "docker --version"

					echo "Build"
	
			}
		}


		stage('compile') {
			steps {
					sh "mvn clean compile"
					echo "Build"
	
			}
		}
		stage('Test') {
			steps {
					echo "Test"
					sh "mvn test"
	
			}
		}
		stage('Integration Test') {
			steps {
					echo"Integration Test"
					sh "mvn failsafe:integration-test failsafe:verify"
	
			}
		}
	} 
	post {
		always {
			echo "I run always"
		}
		success {
			echo "I run when you are successful"
		}
		failure {
			echo "I run when you fail"
		}
	}
}
