## Project Setup

#### 1. Clona tu plantilla base en una carpeta nueva

```sh
git clone https://github.com/cristopher-factura/safe_basets_admin.git nombre-nuevo-proyecto
```

#### 2. Entra a la carpeta

```sh
cd nombre-nuevo-proyecto
```

#### 3. Renombra el origen para que sea tu "fuente de actualizaciones"

```sh
git remote rename origin upstream
```

#### 4. Vincula el proyecto a su propio repositorio  (nuevo proyecto)
```sh
git remote add origin https://github.com/tu-usuario/proyecto-actual.git
```

#### 5. Sube el código inicial a tu nuevo repo
```sh
git push -u origin main
```

------------
### Actualizar el proyecto con cambios de la plantilla base

Cuando la plantilla base se actualiza, puedes traer esos cambios a tu proyecto sin sobrescribir tus modificaciones locales utilizando Git. Para ello, primero asegúrate de haber configurado la plantilla base como un *remote* llamado `upstream`. Luego, ejecuta:

```sh
git pull upstream main
```
De esta manera tendremos actualizado el codigo del proyecto base en todos los proyectos.
