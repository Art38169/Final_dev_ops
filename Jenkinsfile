pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'docker run --rm -v "$PWD":/app -w /app node:24-alpine npm install' }
    }
    stage('Test') {
      steps { sh 'docker run --rm -v "$PWD":/app -w /app node:24-alpine node --test' }
    }
    stage('Deploy') {
      parallel {
        stage('Target') {
          steps { sh '''
            O="-o StrictHostKeyChecking=no"
            ssh $O laborant@target "command -v node || (curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/ns.sh && sudo -E bash /tmp/ns.sh && sudo apt-get install -y nodejs)"
            tar czf app.tgz index.js node_modules myapp.service
            scp $O app.tgz laborant@target:/tmp/
            ssh $O laborant@target "sudo mkdir -p /opt/myapp && sudo tar xzf /tmp/app.tgz -C /opt/myapp && sudo cp /opt/myapp/myapp.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl enable myapp && sudo systemctl reset-failed myapp; sudo systemctl restart myapp"
            for i in 1 2 3 4 5 6 7 8 9 10; do ssh $O laborant@target "curl -s localhost:4444" && exit 0; sleep 2; done; exit 1
          ''' }
        }
        stage('Docker') {
          steps { sh '''
            O="-o StrictHostKeyChecking=no"
            tar czf docker.tgz index.js node_modules Dockerfile
            scp $O docker.tgz laborant@docker:/tmp/
            ssh $O laborant@docker "rm -rf ~/build && mkdir ~/build && tar xzf /tmp/docker.tgz -C ~/build && cd ~/build && docker build -t myapp . && (docker rm -f myapp || true) && docker run -d --name myapp --restart always -p 4444:4444 myapp && sleep 2 && curl -s localhost:4444"
          ''' }
        }
        stage('Kubernetes') {
          steps { sh '''
            kubectl create configmap myapp-code --from-file=index.js --dry-run=client -o yaml | kubectl apply -f -
            kubectl apply -f k8s.yaml
            kubectl rollout restart deployment/myapp
            kubectl rollout status deployment/myapp --timeout=180s
            kubectl get deploy,svc,endpoints myapp
          ''' }
        }
      }
    }
  }
}
