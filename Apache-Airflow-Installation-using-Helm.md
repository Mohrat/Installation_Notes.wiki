**Installation Steps for Apache Airflow on Kubernetes using Helm**

**1. Helm Installation:**
   - Add the Apache Airflow Helm repository:
     ```bash
     helm repo add apache-airflow https://airflow.apache.org
     ```
   - Upgrade and install Apache Airflow using Helm:
     ```bash
     helm upgrade --install airflow apache-airflow/airflow --namespace airflow --create-namespace
     ```

**2. Check Helm Releases:**
   - List all Helm releases:
     ```bash
     helm list
     ```
   - Upgrade Apache Airflow (if needed):
     ```bash
     helm upgrade airflow apache-airflow/airflow --namespace airflow
     ```

**3. Set Kubernetes Context:**
   - Set the current Kubernetes context to the "airflow" namespace:
     ```bash
     kubectl config set-context --current --namespace=airflow
     ```

**4. Check Running Pods:**
   - View the pods running in the "airflow" namespace:
     ```bash
     kubectl get pods
     ```

**5. Port Forwarding:**
   - Forward ports to access Apache Airflow UI:
     ```bash
     kubectl port-forward pod/airflow-pod-name 8080:8080 --address='0.0.0.0'
     ```
     - Access Apache Airflow UI at `http://localhost:8080`

**6. Helm Uninstalling:**
   - Delete the Apache Airflow release and its resources:
     ```bash
     helm delete airflow --namespace airflow
     ```
     - This will uninstall Apache Airflow.

**Reference:**
   - For more details and configurations, refer to the official Apache Airflow Helm chart documentation at [https://airflow.apache.org/docs/helm-chart/stable/index.html](https://airflow.apache.org/docs/helm-chart/stable/index.html).

Note: Replace `airflow-pod-name` with the actual name of the Apache Airflow pod obtained from the `kubectl get pods` command. Adjust values and commands based on your specific setup and requirements.