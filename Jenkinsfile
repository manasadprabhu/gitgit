pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1.Checkout code'){
      steps{
        checkout scm
      }
    }
    stage('2.Application Build and test'){
      steps{
        echo "verifying python syntax.."
        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }
    stage('3.Build and tag docker image'){
      steps{
        echo "Building image tagged with build ..."
        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .'
      }
    }
    stage('4.push image to repository'){
      steps{
        echo "pushing versioned image "
        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:%BUILD_NUMBER%'

        bat '"C:\\Users\\sujan\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:latest'
      }
    }
  }
  post{
    success{
      echo "pipeline successful Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry"
    }
  }
}
