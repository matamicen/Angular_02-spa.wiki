Creo el REPO sin README en BITBUCKET

# Paso 1)
git config --global user.name "Matias" <br>
git config --global user.email "matademobit@gmail.com"  <br>

**Esto es paraa chequear que usuario y email tiene seteado GIT (no es obligatorio hacerlo)**
git config user.name (devuele el usuario seteado)
git config user.email (devuele el mail seteado)

# Paso 2)
git init  <br>

# Paso 3)
git remote add origin https://matademobit@bitbucket.org/matademobit/demosts3.git  <br>
**o si ya esta apuntando a un REPO y se desea cambiarlo se debe setear asi la nueva URL del REPO:**
 <br>
git remote set-url origin https://matademobit@bitbucket.org/matademobit/demosts3.git <br>
**Para saber a donde apunta el Repo remoto:**
git remote -v

# Paso 4)
**Hago los commit en Visual Studio CODE** y luego:

git push -u origin master  <br>






