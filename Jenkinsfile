pipeline{
    agent any
    pipeline{
    agent any
tools {
        maven 'mymaven'
    }

    parameters{
        string(name: 'Person', defaultValue: 'Sundar', description: 'Name of the person')
        string(name: 'Tool', defaultValue: 'Jenkins', description: 'Tool to learn')
        choice(name: 'ENV', choices: ['Dev', 'Test', 'Prod'], description: 'environment')
        choice(name: 'branch', choices: ['dev', 'feature', 'Master'])
    }
    stages{
        stage('parameter-demo'){
            when {
                expression { params.ENV == 'Test' }
            }
            steps {
                git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
                echo "Hello ${params.Person}"
                echo "Learning ${params.Tool}"
                echo "Working on the ${params.ENV} environment"
                echo "Working on the ${params.branch} Branch"
            }
        }
    }
}    

    parameters{
        string(name: 'Person', defaultValue: 'Sundar', description: 'Name of the person')
        string(name: 'Tool', defaultValue: 'Jenkins', description: 'Tool to learn')
        choice(name: 'ENV', choices: ['Dev', 'Test', 'Prod'], description: 'environment')
        choice(name: 'branch', choices: ['dev', 'feature', 'Master'])
    }
    stages{
        stage('parameter-demo'){
            when {
                expression { params.ENV == 'Test' }
            }
            steps {
                git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
            }
                echo "Hello ${params.Person}"
                echo "Learning ${params.Tool}"
                echo "Working on the ${params.ENV} environment"
                echo "Working on the ${params.branch} Branch"
            }
        }
    }
}
