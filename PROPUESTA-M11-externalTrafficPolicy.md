# Propuesta M11: Gateway con externalTrafficPolicy Cluster

Estado: aplicada al módulo (puntos 1 a 4) tras probarla en el lab el 2026-11-20: `helm upgrade` dejó el Service en `Cluster` y el Gateway respondió 200 por worker1 y worker2. Punto 5 (M10) pendiente de decisión. Fecha original: 2026-11-18.

## Problema

En el lab de M11 el Service del Gateway (`gateway-principal-nginx`) se crea con `externalTrafficPolicy: Local`. Comprobado en el lab del propietario: el NodePort solo respondía en el nodo del pod (`cka-worker2`, 172.16.46.129) y se colgaba en los demás (`cka-worker1`, 172.16.46.128). El texto actual de 7.6 lo explica como excepción y obliga a buscar la IP del nodo del pod, lo que complica el lab y contradice la regla de M10 de que NodePort responde en todos los nodos.

## Causa

El chart de NGINX Gateway Fabric trae `nginx.service.externalTrafficPolicy: Local` por defecto. Verificado con `helm show values oci://ghcr.io/nginx/charts/nginx-gateway-fabric` (chart 2.9.0); admite `Cluster` o `Local`. Es el mismo bloque `nginx.service` donde 7.5 ya fija `type=NodePort`, y ese ajuste sí llegó al Service del Gateway.

## Cambios propuestos (en M11 de la raíz y en `src/content/modulos/ingress-gateway-api.md`)

1. **7.5, helm install de ngf:** añadir el flag `--set nginx.service.externalTrafficPolicy=Cluster` y una frase: el valor por defecto del chart es `Local`, con el que el NodePort solo responde en los nodos que tienen un pod del Gateway; con `Cluster` responde en todos, como el NodePort de M10.
2. **7.6:** sustituir el bloque actual sobre `Local` por una comprobación corta (`kubectl get svc gateway-principal-nginx -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'`, salida `Cluster`). El `curl` vuelve a usar la IP de nodo de 7.2 (172.16.46.128) y el puerto real (30950).
3. **Lab guiado, paso 4:** los dos `curl` usan la misma IP de nodo; quitar "en el nodo donde corre su pod".
4. **Bitácora (`ARQUITECTURA-V2.md`):** cambiar la línea sobre `Local` por una que diga que el lab fija `Cluster` por Helm.
5. **Opcional, M10 (5.2 NodePort):** frase que aclare que NodePort responde en todos los nodos salvo con `externalTrafficPolicy: Local`.

## Incertidumbres

- El flag está verificado solo en el chart, no en un cluster.
- No se sabe si `helm upgrade` actualiza el Service ya existente del Gateway; podría requerir recrear `gateway-principal`, lo que cambiaría los pasos del módulo.

## Prueba previa en el lab (antes de tocar el módulo)

    helm upgrade ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric -n nginx-gateway \
      --set nginx.service.type=NodePort --set nginx.service.externalTrafficPolicy=Cluster
    kubectl get svc gateway-principal-nginx -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
    curl -s -o /dev/null -w "%{http_code}\n" --max-time 5 -H "Host: tienda-gw.local" http://172.16.46.128:$PORT_GW/

Esperado: `Cluster` y `200` también por worker1. Si sigue en `Local`, habría que borrar y recrear el Gateway.

## Siguiente paso

Aplicar los cambios solo cuando el propietario confirme el resultado de la prueba y apruebe la propuesta.
