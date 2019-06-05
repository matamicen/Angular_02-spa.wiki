**1) Agregar en app.module.ts:** <br>
```
...
import { FormsModule} from '@angular/forms';
...
imports: [
    BrowserModule,
    appRouting,
    HttpModule,
    FormsModule
  ],
...
```

**2) Copio el primer form que vemos en bootstrap y lo adaptamos con los campos que necesitamos** <br>

**3) se le agrega al componente del formulario:** <br>
```
import { NgForm } from '@angular/forms';
...
 creoHeroe = {
    nombre: '',
    bio: '' ,
    img: '',
    aparicion: '',
    casa:''
   }
...
  guardar(forma:NgForm) {
    console.log("guardo los cambios");
    console.log("NgForm forma: ", forma);
    console.log("forma value: ", forma.value);
    console.log("creoHeroe ", this.creoHeroe);
}
```

4) se agrega al HTML del formulario: <br>
```
<form (ngSubmit)="guardar(forma)" #forma="ngForm"  >
...
   <input type="text" class="form-control" id="exampleInputEmail1"
     aria-describedby="emailHelp" 
      placeholder="Nombre"
       name="nombre"
       [(ngModel)]="creoHeroe.nombre"
       >
...
<button type="submit" class="btn btn-primary">Submit</button>
</form>
```