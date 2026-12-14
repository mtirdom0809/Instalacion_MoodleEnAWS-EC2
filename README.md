# Práctica: Instalación de Moodle en una instancia EC2 (AWS Academy)

**Alumna:** Mirian Tirado Domínguez  
**Curso:** 2º CFGM SMR - IES Alixar  
**IP elástica utilizada:** 100.57.178.64  

## Objetivos
- Lanzar y configurar una instancia EC2 Ubuntu Server 24.04 (`t3.small`, 20 GiB `gp3`) con IP elástica en AWS Academy Learner Lab.
- Configurar un Security Group (`sg-moodle`) con las reglas mínimas necesarias (SSH a mi IP, HTTP y HTTPS).
- Instalar y configurar una pila LAMP (Linux, Apache 2, MariaDB y PHP 8.3).
- Instalar Moodle 5.3 LTS por línea de comandos y configurar su tarea programada (`cron`).
- Verificar el funcionamiento del sistema y crear un curso de prueba.

## Capturas del proceso

### Captura 1: Reglas de entrada del Security Group sg-moodle
![Captura 1](images/captura1.png)

### Captura 2: IP elástica asociada a la instancia moodle-Mirian
![Captura 2](images/captura2.png)

### Captura 3: Conexión por SSH a la instancia
![Captura 3](images/captura3.png)

### Captura 4: Salida de php -v y comprobación de la extensión sodium activa
![Captura 4](images/captura4.png)

### Captura 5: Consola de MariaDB tras ejecutar SHOW DATABASES; mostrando la base moodle
![Captura 5](images/captura5.png)

### Captura 6: Final de la instalación de Moodle por CLI completada correctamente
![Captura 6](images/captura6.png)

### Captura 7: Salida de sudo crontab -u www-data -l
![Captura 7](images/captura7.png)

### Captura 8: Página de inicio de Moodle funcionando en el navegador
![Captura 8](images/captura8_1.png)

![Captura 8](images/captura8_2.png)

### Captura 9: Informe de comprobaciones de estado en Moodle
![Captura 9](images/captura9.png)

### Captura 10: Curso de prueba Mirian creado y accesible
![Captura 10](images/captura10.png)


## Preguntas

**1. ¿Por qué `moodledata` no puede estar dentro del directorio web?**  
Porque en `moodledata` se almacenan todos los archivos privados subidos a la plataforma (entregas de alumnado, exámenes, copias de seguridad, datos de sesiones y cachés). Si estuviera dentro del directorio público de Apache (`/var/www/moodle/public`), cualquier usuario externo podría intentar acceder o descargar esos archivos directamente desde el navegador saltándose la autenticación de Moodle, además del riesgo de que se ejecutaran scripts maliciosos subidos como adjuntos.

**2. ¿Qué ocurre en Moodle si el cron no se ejecuta?**  
Aunque la web de Moodle sigue abriéndose, dejan de procesarse todas las tareas automáticas en segundo plano: no se envían correos ni avisos de los foros, no se generan las copias de seguridad programadas, no se actualizan estadísticas ni tareas asíncronas y no se limpian sesiones ni cachés antiguas, acumulando basura en el disco y mostrando una advertencia en el informe de estado del sitio.

## Reflexión
Lo que más atención me ha exigido en esta práctica ha sido coordinar todos los pasos de la pila LAMP antes de lanzar la instalación de Moodle, actualizando MariaDB a la versión 11.4 LTS requerida por Moodle 5.3, ajustando los límites de PHP 8.3 tanto para Apache como para CLI y configurando el VirtualHost apuntando al subdirectorio `/var/www/moodle/public`. También fue clave gestionar bien los permisos: dar escritura temporal a `www-data` para que el instalador pudiera crear `config.php` y devolver después la propiedad de `/var/www/moodle` a `root` por seguridad, dejando `/var/moodledata` fuera del directorio web y activando el `cron` cada minuto.