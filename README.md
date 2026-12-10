Migración de Máquinas Virtuales entre Nodos Proxmox

Guía paso a paso para migrar una máquina virtual (VM) entre dos servidores Proxmox independientes (fuera de clúster) utilizando copias de seguridad comprimidas (vzdump) y transferencia directa por red (rsync).

📋 Requisitos previos

• Acceso root o con privilegios suficientes en ambos nodos (vía Web UI y SSH).
• Conectividad de red (puerto SSH 22) entre el servidor de origen y el de destino.
• Espacio en disco suficiente en /var/lib/vz/dump/ en ambos servidores para almacenar temporalmente la copia comprimida.

1. Generación de la copia de seguridad (Nodo de origen)

Empaqueta el disco y la configuración de la máquina virtual en un archivo .vma.zst.

Vía Interfaz Web

1. Accede al panel web del Proxmox de origen y selecciona la VM.
2. Navega a Copia de seguridad > Copia de seguridad ahora.
3. Selecciona el almacenamiento (habitualmente local) y el modo de compresión ZSTD.
4. Pulsa Copia de seguridad y espera a que la consola muestre TASK OK.

Vía Consola (SSH)

Ejecuta el siguiente comando sustituyendo <VMID> por el ID de la máquina virtual:
bash
vzdump <VMID> --mode stop --compress zstd --dumpdir /var/lib/vz/dump/
Usa el código con precaución.
[!NOTE]
El archivo generado se guardará por defecto en /var/lib/vz/dump/ con el formato vzdump-qemu-<VMID>-<FECHA>.vma.zst.

2. Transferencia del backup al servidor de destino

Transfiere el archivo generado desde el servidor de origen hacia el directorio de backups del servidor de destino (/var/lib/vz/dump/).
Desde la consola del servidor de origen, ejecuta:
bash
rsync -avh --progress --partial /var/lib/vz/dump/vzdump-qemu-<VMID>-*.vma.zst root@<IP_DESTINO>:/var/lib/vz/dump/
Usa el código con precaución.
Parámetros utilizados:
• -avh: Conserva permisos, muestra detalles de la operación y formatea los tamaños en unidades legibles.
• --progress: Muestra el porcentaje de progreso y la velocidad de transferencia en tiempo real.
• --partial: Permite reanudar la transferencia si se interrumpe la conexión.
[!TIP]
Si prefieres utilizar un entorno gráfico en Windows, puedes realizar esta transferencia mediante WinSCP o FileZilla conectándote por SFTP a ambos nodos.

3. Restauración de la VM (Nodo de destino)

Despliega la máquina virtual en el servidor de destino asignándole un nuevo identificador (<NUEVO_VMID>).
[!IMPORTANT]
Reglas para asignar el <NUEVO_VMID>:
• Debe ser un número entero mayor o igual a 100 (el rango 0–99 está reservado para el sistema).
• Debe estar libre en el nodo de destino (no puede coincidir con otra VM o contenedor existente).
• Puede reutilizarse el mismo ID de origen si está disponible en el destino.

Vía Interfaz Web

1. En el Proxmox de destino, ve al almacenamiento local > Backups (o Contenido).
2. Selecciona el archivo .vma.zst transferido y haz clic en Restaurar.
3. Asigna un VM ID libre, elige el almacenamiento de destino para los discos y confirma.

Vía Consola (SSH)

Ejecuta qmrestore indicando la ruta del backup y el nuevo ID (por ejemplo, 105):
bash
qmrestore /var/lib/vz/dump/vzdump-qemu-<VMID>-*.vma.zst 105
Usa el código con precaución.
(Si necesitas restaurar los discos en un almacenamiento específico distinto al predeterminado, añade --storage <NOMBRE_ALMACENAMIENTO> al final del comando).

4. Checklist de verificación post-migración

• [ ] Arranque: La VM inicia correctamente y el sistema operativo carga sin errores.
• [ ] Puentes de red: La interfaz virtual (vmbr0, etc.) está asignada al puente correcto en el hardware de la VM.
• [ ] Direccionamiento IP: La IP, máscara, puerta de enlace y DNS son válidos para la red del nuevo nodo.
• [ ] Limpieza: Se han eliminado los archivos temporales .vma.zst en /var/lib/vz/dump/ de ambos servidores tras confirmar que todo funciona.
