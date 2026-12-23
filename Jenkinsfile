pipeline {
  agent any
  stages {
    stage('Run Ansible') {
      steps {
        withCredentials([sshUserPrivateKey(
          credentialsId: 'ansible-ssh',
          keyFileVariable: 'KEY',
          usernameVariable: 'SSH_USER'
        )]) {
          sh 'ansible-playbook -i inventory.ini playbook.yml --private-key "$KEY" -u "$SSH_USER"'
        }
      }
    }
  }
}
