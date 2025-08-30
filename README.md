To Run This Application 

 - Create A virtual Env
   - python -m venv myvenv
   - virtualenv myenv (for linux)

 - Activate The Virtual Env
   - source myenv/bin/activate (for linux)
   - myvenv/Scripts/activate
  

  -  Install Packages
    - pip install -r requirements.txt

  - For Run This Applications
    - python manage.py runserver 0.0.0.0:8000
   
  - You may need some os level dependencies in linux
    - apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    zlib1g-dev \
    libffi-dev \
    libpq-dev \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

  Docker image: docker.io/rainmvc/rapidcompetitions:latest

  K8s manifests:
  - k8s-deployment.yaml
  - k8s-service.yaml

  To deploy:
  kubectl apply -f k8s-deployment.yaml
  kubectl apply -f k8s-service.yaml

