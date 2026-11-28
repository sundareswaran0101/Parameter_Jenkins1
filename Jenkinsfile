pipeline{
    agent any

    parameters{
        string(name: 'Person', defaultValue: 'Sundar', description: 'Name of the person')
        string(name: 'Tool', defaultValue: 'Jenkins', description: 'Tool to learn')
        choice(name: 'ENV', choices: ['Dev', 'Test', 'Prod'], 'description:environment')
        choice(name: 'branch', choices: ['dev', 'feature', 'Master'])
    }
    stages{
        stage('parameter-demo'){
            steps{
                echo "Hello ${params.Person}"
                echo "Learning ${params.Tool}"
                echo "Working on the ${params.ENV} Environment"
                echo "Working on the ${params.branch} Branch
            }
        }
    }
}