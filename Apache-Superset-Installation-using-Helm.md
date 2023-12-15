Welcome to the Installation wiki!
**Installation Steps for Apache Superset on Kubernetes using Helm**

**Prerequisites:**
- Minikube
- Docker
- Helm 3
- kubectl

1. **Create Superset Namespace:**
   ```bash
   kubectl create namespace superset
   kubectl config set-context --current --namespace=superset
   ```

2. **Add the Superset Helm Repository:**
   ```bash
   helm repo add superset https://apache.github.io/superset
   ```

3. **Update Helm Repositories:**
   ```bash
   helm repo update
   ```

4. **Download and Update values.yaml:**
   - Download the `values.yaml` file from [here](https://github.com/apache/superset/blob/master/helm/superset/values.yaml).
   - Update the `SECRET_KEY` in the `values.yaml` file using one of the following approaches:
     - **Using extraSecretEnv.SUPERSET_SECRET_KEY:**
       a. Create a Kubernetes secret containing the SECRET_KEY:
          ```bash
          kubectl create secret generic superset-secret --from-literal=SECRET_KEY=$(openssl rand -base64 42)
          ```
       b. Modify `values.yaml`:
          ```yaml
          extraSecretEnv:
            SUPERSET_SECRET_KEY:
              secretKeyRef:
                name: superset-secret
                key: SECRET_KEY
          ```

5. **Install Superset with Helm:**
   ```bash
   helm upgrade --install --values values.yaml superset superset/superset
   helm status superset --namespace superset
   ```

6. **Check Running Pods:**
   ```bash
   kubectl get pods --namespace superset
   ```

7. **Get External IP Address:**
   ```bash
   kubectl get service superset --namespace superset
   ```

8. **Port Forwarding:**
   ```bash
   kubectl port-forward pod/superset-pod-name 8088:8088 --address='0.0.0.0'
   ```
   - Access Superset at `http://localhost:8088`
   - Admin credentials: Username - admin, Password - admin

9. **Additional Commands:**
   - Check port usage:
     ```bash
     netstat -a | grep 5342
     ```
   - Find PostgreSQL executable path:
     ```bash
     which psql
     ```
   - Start and stop PostgreSQL as a service:
     ```bash
     brew services start postgresql
     brew services stop postgresql
     ```
   - Connect to PostgreSQL:
     ```bash
     psql -d postgres -U postgres
     ```
   - Find PostgreSQL port usage:
     ```sql
     SELECT * FROM pg_settings WHERE name = 'port';
     ```
   - Find total counts in PostgreSQL Table:
     ```sql
     SELECT COUNT(*) FROM Table_Name;
     ```

   - Helm commands:
     ```bash
     helm list
     helm repo list
     helm repo update
     helm repo remove superset2
     helm uninstall superset --namespace superset
     helm version
     helm env
     ```
   - Use `host.docker.internal` instead of `localhost` for server name when using Apache Superset with PostgreSQL.

Note: Replace `superset-pod-name` with the actual name of the Superset pod obtained from the `kubectl get pods` command. Adjust values and commands based on your specific setup and requirements.