# TorchServe Deployment

This directory contains Kubernetes deployment files for a TorchServe model serving application with GPU support.

## Overview

TorchServe is a flexible and easy-to-use tool for serving PyTorch models in production. This deployment configuration includes:

- **GPU-enabled TorchServe container** with NVIDIA GPU support
- **ConfigMap** for TorchServe configuration
- **Persistent volume** for model storage
- **Multi-port service** for inference, management, and metrics

## Files

- `configmaptorchserve.yaml` - ConfigMap containing TorchServe configuration properties
- `torchserve-deployment.yaml` - Kubernetes Deployment for TorchServe with GPU support

## Configuration

### TorchServe Configuration (ConfigMap)

The ConfigMap defines the following key settings:

- **Inference Address**: `http://0.0.0.0:8080` - Main inference endpoint
- **Management Address**: `http://0.0.0.0:8081` - Model management API
- **Metrics Address**: `http://0.0.0.0:8082` - Metrics and monitoring endpoint
- **Model Store**: `/home/model-server/model-store` - Directory for model files
- **Workflow Store**: `/home/model-server/wf-store` - Directory for workflow files
- **Pre-loaded Model**: `multispk_20250121_tts.mar` - Text-to-Speech model

### Deployment Configuration

- **Container Image**: `ocir.us-ashburn-1.oci.oraclecloud.com/idug9ggm4eiw/voicemorphing_base_torchserve:2.0.0`
- **GPU Support**: NVIDIA GPU with 1 GPU limit
- **Node Selection**: Requires nodes with `nodepool: torchserve` label
- **Tolerations**: Configured for NVIDIA GPU nodes
- **Image Pull Secrets**: Uses `ocir-creds` for Oracle Cloud Infrastructure Registry

## Prerequisites

1. **Kubernetes Cluster** with GPU support
2. **NVIDIA GPU nodes** with appropriate drivers and runtime
3. **Oracle Cloud Infrastructure Registry** access (for image pulling)
4. **Persistent Volume** named `fss-voiceengine-models` for model storage
5. **Image Pull Secret** named `ocir-creds` for OCI registry authentication

## Deployment

1. **Create the ConfigMap**:
   ```bash
   kubectl apply -f configmaptorchserve.yaml
   ```

2. **Deploy TorchServe**:
   ```bash
   kubectl apply -f torchserve-deployment.yaml
   ```

3. **Verify deployment**:
   ```bash
   kubectl get pods -l app=torchserve
   kubectl logs -l app=torchserve
   ```

## Service Endpoints

Once deployed, TorchServe will be available on the following ports:

- **Port 8080**: Inference API (main endpoint for model predictions)
- **Port 8081**: Management API (model registration, loading, unloading)
- **Port 8082**: Metrics API (monitoring and health checks)
- **Port 7070**: Additional service port
- **Port 7071**: Additional service port

## Model Management

The deployment is configured to automatically load the `multispk_20250121_tts.mar` model on startup. To manage models:

1. **Check loaded models**:
   ```bash
   curl http://<pod-ip>:8081/models
   ```

2. **Register a new model**:
   ```bash
   curl -X POST http://<pod-ip>:8081/models?url=<model-url>
   ```

3. **Get model status**:
   ```bash
   curl http://<pod-ip>:8081/models/<model-name>
   ```

## Monitoring

- **Health Check**: `http://<pod-ip>:8082/ping`
- **Metrics**: `http://<pod-ip>:8082/metrics`
- **Model Metrics**: `http://<pod-ip>:8082/models/<model-name>/metrics`

## Customization

### Environment Variables

The deployment includes several environment variables that can be modified:

- `GPUS__DEVICES`: GPU device selection (default: "0")
- `METRICS_MODE`: Metrics collection mode (default: "logical")
- `ENABLE_METRICS_API`: Enable/disable metrics API (default: "true")

### Configuration Properties

Modify the ConfigMap to adjust TorchServe behavior:

- `number_of_netty_threads`: Number of worker threads
- `job_queue_size`: Request queue size
- `max_request_size`: Maximum request size
- `max_response_size`: Maximum response size
- `default_workers_per_model`: Default workers per model

## Troubleshooting

1. **Check pod status**:
   ```bash
   kubectl describe pod <torchserve-pod-name>
   ```

2. **View logs**:
   ```bash
   kubectl logs <torchserve-pod-name>
   ```

3. **Verify GPU allocation**:
   ```bash
   kubectl describe node <node-name>
   ```

4. **Check persistent volume**:
   ```bash
   kubectl get pvc fss-voiceengine-models
   ```

## Security Considerations

- Ensure proper RBAC permissions for the service account
- Use network policies to restrict access to TorchServe ports
- Regularly update the container image for security patches
- Secure the persistent volume containing model files

## Support

For issues related to:
- **TorchServe**: Check the [official documentation](https://pytorch.org/serve/)
- **Kubernetes**: Refer to [Kubernetes documentation](https://kubernetes.io/docs/)
- **Oracle Cloud**: Consult [OCI documentation](https://docs.oracle.com/en-us/iaas/)

---

## License

Copyright (c) 2024 Oracle and/or its affiliates.

Licensed under the Universal Permissive License (UPL), Version 1.0.

See LICENSE for more details.

ORACLE AND ITS AFFILIATES DO NOT PROVIDE ANY WARRANTY WHATSOEVER, EXPRESS OR IMPLIED, FOR ANY SOFTWARE, MATERIAL OR CONTENT OF ANY KIND CONTAINED OR PRODUCED WITHIN THIS REPOSITORY, AND IN PARTICULAR SPECIFICALLY DISCLAIM ANY AND ALL IMPLIED WARRANTIES OF TITLE, NON-INFRINGEMENT, MERCHANTABILITY, AND FITNESS FOR A PARTICULAR PURPOSE. FURTHERMORE, ORACLE AND ITS AFFILIATES DO NOT REPRESENT THAT ANY CUSTOMARY SECURITY REVIEW HAS BEEN PERFORMED WITH RESPECT TO ANY SOFTWARE, MATERIAL OR CONTENT CONTAINED OR PRODUCED WITHIN THIS REPOSITORY. IN ADDITION, AND WITHOUT LIMITING THE FOREGOING, THIRD PARTIES MAY HAVE POSTED SOFTWARE, MATERIAL OR CONTENT TO THIS REPOSITORY WITHOUT ANY REVIEW. USE AT YOUR OWN RISK.
# TorchServe
