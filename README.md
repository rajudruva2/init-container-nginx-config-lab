# Init Container Lab: Prepare Nginx Configuration

## Scenario
Before Nginx starts, an init container creates an Nginx configuration file named
`app.conf` in a shared `emptyDir` volume. The main Nginx container mounts that
volume at `/etc/nginx/conf.d` and starts using the generated configuration.

No custom Docker image or external files are required.

## Repository structure
```text
init-container-nginx-config-lab/
├── README.md
└── k8s/
    └── nginx-init-config.yaml
```

## Deploy
```bash
kubectl apply -f k8s/nginx-init-config.yaml
kubectl get pods -n init-config-lab
```

## Verify init container
```bash
kubectl logs deployment/nginx-app -n init-config-lab -c setup-config
```

## Verify generated configuration
```bash
kubectl exec deployment/nginx-app -n init-config-lab -- \
  cat /etc/nginx/conf.d/app.conf
```

## Access the application
```bash
kubectl port-forward service/nginx-service 8080:80 -n init-config-lab
```
Open `http://localhost:8080`. Expected response:

`Welcome! Configuration created by Init Container.`

## Student troubleshooting tasks
1. Remove the `cat` command from the init container and recreate the Pod. Observe the Nginx startup failure because its config directory is empty.
2. Change `app.conf` to `wrong.conf` and inspect the Nginx default response.
3. Change the main container mount path and inspect the startup behavior.
4. Add an invalid Nginx directive to `app.conf` and inspect the main container logs.
5. Restore the correct configuration and verify the application.

## Cleanup
```bash
kubectl delete namespace init-config-lab
```

## Learning point
Init containers run to completion before main application containers start. The shared
`emptyDir` lets the init container prepare a file that the main container consumes.
