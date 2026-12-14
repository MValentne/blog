+++
title = 'Sistemas De Archivos'
date = '2026-11-23T22:05:10-03:00'
draft = true
toc = true                 # índice automático al inicio (opcional)
author = 'Valentino Mendé'
tags = ['Sistema Operativo']
categories = ['Computación']
+++

## Parte 1: Concepto de Archivo, Directorios y Estructuras en Disco/Memoria

1. **Concepto de Archivo y Métodos de Acceso:** ¿Qué es un archivo desde la perspectiva lógica del sistema operativo y en qué se diferencian los métodos de acceso secuencial, directo e indexado?

2. **Estructura de Directorios y Enlaces (Duros vs. Simbólicos):** ¿Cómo evoluciona la organización de directorios (desde el nivel único hasta el grafo acíclico) y cuál es la diferencia entre un enlace duro (*hard link*) y un enlace simbólico (*soft link*) a nivel de i-nodo?

3. **Estructuras en Disco (Superbloque y FCB / i-nodo):** ¿Cuáles son las estructuras fundamentales que guarda un sistema de archivos en el disco (bloque de arranque, bloque de control de volumen/superbloque y bloque de control de archivo o FCB/i-nodo)?

4. **Ciclo de Vida de `open()` y `read()` en Memoria:** ¿Qué estructuras mantiene el kernel en la memoria RAM (tabla de montaje, tabla de archivos abiertos del sistema y tabla por proceso) y qué sucede paso a paso cuando un proceso ejecuta `open()` y `read()`?

---

## Parte 2: Métodos de Asignación de Espacio y Gestión del Espacio Libre

5. **Asignación Contigua vs. Enlazada (FAT):** ¿Cuáles son las ventajas y desventajas de la asignación contigua (fragmentación externa) frente a la asignación enlazada, y cómo resuelve la Tabla de Asignación de Archivos (FAT) los accesos aleatorios lentos de la lista enlazada?

6. **Asignación Indexada e Estructura del i-nodo en UNIX:** ¿Cómo funciona la asignación indexada y de qué manera la estructura del i-nodo tradicional (punteros directos, indirectos simples, dobles y triples) permite manejar eficientemente tanto archivos pequeños como de varios terabytes?

7. **Gestión del Espacio Libre (Bitmap, Lista Enlazada y TRIM):** ¿Cómo gestiona el sistema operativo los bloques libres mediante un vector de bits (*bitmap*), listas enlazadas o agrupamiento, y qué función cumple el comando `TRIM` en unidades de estado sólido (SSD)?

8. **Rendimiento y Caché Unificada de Páginas:** ¿Por qué la ausencia de una caché de páginas unificada produce el problema de "doble caché" (*double caching*) al combinar E/S tradicional con archivos mapeados (`mmap`), y cómo lo resuelven los sistemas de archivos modernos?

---

## Parte 3: Protección, Consistencia y Sistemas Remotos (NFS)

9. **Mecanismos de Protección (Permisos UNIX vs. ACLs):** ¿Cómo funciona el esquema de permisos tradicional de tres clases en UNIX (`rwx` para propietario, grupo y otros) frente a las Listas de Control de Acceso (ACL), y cómo se interpreta la representación octal (ej. `chmod 754`)?

10. **Recuperación y Verificadores de Consistencia (`fsck`/`chkdsk`):** ¿Por qué un corte repentino de energía puede dejar los metadatos en un estado inconsistente y qué comprobaciones realiza un verificador de consistencia durante el arranque?

11. **Sistemas de Archivos con Registro (*Journaling*) y Copia en Escritura (CoW):** ¿Cómo funciona el registro de transacciones (*journaling*) para garantizar la consistencia inmediata tras una caída sin revisar todo el volumen, y en qué consiste la técnica de Copia en Escritura (*Copy-on-Write*) usada en ZFS/APFS/Btrfs?

12. **Montaje, VFS y Sistemas Remotos (NFS):** ¿Qué rol cumple la capa de Sistema de Archivos Virtual (VFS), cómo se montan volúmenes remotos vía NFS y por qué los servidores NFS se diseñan bajo un modelo *stateless* (sin estado) con operaciones idempotentes?
