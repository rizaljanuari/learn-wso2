# WSO2 API Gateway & Micro Integrator Installation Guide (Ubuntu 22.04)

## Prerequisites
- **Ubuntu 22.04** (or any recent Ubuntu/Debian based distro)
- **Java 11** (WSO2 API Manager 4.x and Micro Integrator 4.x require JDK 11)
- **cURL** (for testing the gateway and integrator)
- **Internet connection** (to download the products)
- **WSO2 Micro Integrator** (optional, for integration flows — covered in Section 8)

## 1. Install Java 11
```bash
sudo apt update
sudo apt install -y openjdk-11-jdk
# Verify installation
java -version
```
You should see something like `openjdk version "11.0.xx"`.

## 2. Download WSO2 API Manager (includes the Gateway)
```bash
# Choose a directory to store the product, e.g., /opt/wso2
sudo mkdir -p /opt/wso2 && sudo chown $USER:$USER /opt/wso2
cd /opt/wso2

# Download the latest 4.x release (replace the version if needed)
wget https://github.com/wso2/product-apim/releases/download/v4.2.0/wso2am-4.2.0.zip

# Unzip the archive
unzip wso2am-4.2.0.zip
```
The extracted folder will be `wso2am-4.2.0`.

## 3. Start the API Gateway (Traffic Manager & Publisher are optional)
```bash
cd wso2am-4.2.0/bin
# Start the Gateway (Microgateway profile)
./gateway.sh
```
The gateway listens on **9443** (HTTPS) by default.
You can verify it is running:
```bash
curl -k https://localhost:9443/services/VersionInfoService
```
You should receive an XML response containing the product version.

## 4. Deploy an API to the Gateway
### a. Create a simple API definition (JSON)
Create a file called `simple-api.json` (any location you like):
```json
{
  "name": "HelloAPI",
  "context": "/hello",
  "version": "1.0.0",
  "endpoint": {
    "type": "http",
    "url": "https://postman-echo.com/get"
  }
}
```
### b. Import the API via the admin REST API
```bash
curl -k -X POST \
  https://localhost:9443/api/am/publisher/v4/apis \
  -H "Authorization: Basic $(echo -n admin:admin | base64)" \
  -H "Content-Type: application/json" \
  -d @simple-api.json
```
> **Note:** Default admin credentials are `admin:admin`. Change them after first login.

### c. Publish the API
```bash
curl -k -X POST \
  https://localhost:9443/api/am/publisher/v4/apis/HelloAPI/1.0.0/publish \
  -H "Authorization: Basic $(echo -n admin:admin | base64)"
```

## 5. Test the Deployed API
```bash
curl -k https://localhost:9443/hello/1.0.0
```
You should get the response from the upstream `postman-echo.com` service.

## 6. Basic Administration
- **Change default passwords** – edit `<GATEWAY_HOME>/repository/conf/user-mgt.xml` or use the Management Console (https://localhost:9443/carbon).
- **Enable HTTP (optional)** – modify `<GATEWAY_HOME>/repository/conf/deployment.toml` and set `[[transport.http]]` configuration.
- **Log files** – located at `<GATEWAY_HOME>/repository/logs`.
- **Stop the gateway** – run `./gateway.sh stop` inside the `bin` folder.

## 7. Useful Commands Cheat‑Sheet
### API Gateway / API Manager
| Action | Command |
|--------|---------|
| Start gateway | `./gateway.sh` |
| Stop gateway | `./gateway.sh stop` |
| View logs (live) | `tail -f ../repository/logs/wso2carbon.log` |
| Check version | `curl -k https://localhost:9443/services/VersionInfoService` |

---

## 8. Install and Use WSO2 Micro Integrator

Micro Integrator is a lightweight integration solution that can create integration flows (message routing, transformation, service orchestration) and expose them as endpoints for the API Gateway. It complements the API Gateway by providing the backend integration logic.

### 8.1 Download and Install Micro Integrator
```bash
cd /opt/wso2

# Download the latest Micro Integrator (version 4.2.0 as example)
wget https://github.com/wso2/micro-integrator/releases/download/v4.2.0/wso2mi-4.2.0.zip

# Unzip
unzip wso2mi-4.2.0.zip
```
The extracted folder will be `wso2mi-4.2.0`.

### 8.2 Start Micro Integrator
```bash
cd wso2mi-4.2.0/bin
./micro-integrator.sh
```
Micro Integrator listens on:
- **8290** for HTTP services
- **8253** for HTTPS services
- **9164** for the management console (Carbon)

Verify it is running:
```bash
curl -k https://localhost:8253/services/VersionInfoService
```

### 8.3 Create a Simple Integration (REST API)

The easiest way to create an integration is via the **Management Console**:

1. Open the management console: `https://localhost:9164/carbon`
2. Login with `admin` / `admin`
3. Navigate to **Main → Service Bus → Source View** (or use the REST API wizard)
4. Create a simple REST API that forwards requests to a backend.

Alternatively, you can deploy a **Composite Application (CAR file)**. For a quick start, we can create a simple XML configuration directly in the deployment folder.

Example: create a file `HelloService.xml` in `wso2mi-4.2.0/repository/deployment/server/synapse-configs/default/api`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<api name="HelloService" context="/hello-service" xmlns="http://ws.apache.org/ns/synapse">
    <resource methods="GET">
        <inSequence>
            <payloadFactory media-type="json">
                <format>{"message": "Hello from Micro Integrator!"}</format>
            </payloadFactory>
            <respond/>
        </inSequence>
    </resource>
</api>
```
Micro Integrator will hot‑deploy this API; you can test it:
```bash
curl http://localhost:8290/hello-service
```
Expected response: `{"message": "Hello from Micro Integrator!"}`

### 8.4 Connect Micro Integrator as Backend for API Gateway

Now you can expose the integration as a managed API through the Gateway:

1. In the API Gateway publisher (Section 4), set the endpoint URL to:
   ```
   http://localhost:8290/hello-service
   ```
2. Deploy and publish the API (as in Section 4).
3. Test via the Gateway:
   ```bash
   curl -k https://localhost:9443/hello/1.0.0
   ```
   The Gateway will forward the request to the Micro Integrator integration.

### 8.5 Useful Commands for Micro Integrator
| Action | Command |
|--------|---------|
| Start Micro Integrator | `./micro-integrator.sh` |
| Stop (Ctrl+C) | `Ctrl+C` in the terminal |
| View logs | `tail -f ../repository/logs/wso2carbon.log` |
| Check version | `curl -k https://localhost:8253/services/VersionInfoService` |
| Management console | `https://localhost:9164/carbon` |

### 8.6 Relationship Between API Gateway and Micro Integrator
- **API Gateway** handles API management: security (OAuth, JWT), rate limiting, analytics, developer portal, and API lifecycle.
- **Micro Integrator** handles integration logic: connecting heterogeneous systems, data transformation, service orchestration, and protocol switching.
- **Together**: Expose integrated services as managed, secure, and monitored APIs.

---

**Tip:** For production use, place the gateway behind a reverse‑proxy (NGINX/HAProxy) and secure the keystore with your own certificates.

*Generated on 2026‑05‑07.*