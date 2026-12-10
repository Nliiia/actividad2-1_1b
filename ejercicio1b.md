# Explicación de los pasos seguidos para almacenar un Blog Jekyll en un Bucket de AWS  
## 1  Preparación del sitio
1. Configura _config.yml con baseurl: "" y url: "http://NOMBRE-BUCKET.s3-websiteREGION.amazonaws.com".  
![1](/actividad2-1_1b/images/1.png)

2. Construye el sitio: bundle exec jekyll build
3. Comprueba que _site/index.html y _site/404.html existen.  
![2](/actividad2-1_1b/images/2.png)  
## 2  Creación y configuración del bucket en el servicio S3 de AWS
1. Crea un bucket con un nombre único (NOMBRE-BUCKET): iaw-actividad21-1B-apellido-nombre, en la región de trabajo.  
![3](/actividad2-1_1b/images/3.png)  
2. En Permisos, desactiva Bloquear todo el acceso público y confirma el aviso.  
![4](/actividad2-1_1b/images/4.png)  
3. En Propiedades → Alojamiento de sitios web estáticos, actívalo con documento de índice 
index.html y documento de error 404.html.  
![5](/actividad2-1_1b/images/5.png) 
4. En Permisos → Política del bucket, pega esta política cambiando el nombre:
{
 "Version": "2012-10-17",
 "Statement": [{
 "Sid": "LecturaPublica",
 "Effect": "Allow",
 "Principal": "*",
 "Action": "s3:GetObject",
 "Resource": "arn:aws:s3::: NOMBRE-BUCKET /*"
 }]
}  
![6](/actividad2-1_1b/images/6.png)  
## 3  
-Primera subida: consola
En Objetos → Cargar, arrastra el contenido de _site (no la carpeta).   
![7](/actividad2-1_1b/images/7.png)  
Abre el punto de enlace del sitio web que aparece en Propiedades y comprueba portada, un post, una página interna y una URL 
inexistente (debe salir tu 404).  
![8](/actividad2-1_1b/images/8.png)  

![10](/actividad2-1_1b/images/10.png)   

![9](/actividad2-1_1b/images/9.png) 

