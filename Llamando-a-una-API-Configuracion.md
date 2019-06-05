**1) terminal> npm install @angular/http@latest --save** <br>

**3) lo doy de alta en el app.module: <br>**

```
...
import {HttpModule} from '@angular/http';
…
@NgModule({
 declarations: [
   AppComponent,
   TemplateComponent
 ],
 imports: [
   BrowserModule,
   FormsModule,
   HttpModule
 ],
 providers: [FormService],
 bootstrap: [AppComponent]
})
...
```

**4) teminal> npm install --save rxjs** <br>
**5) teminal> npm install --save rxjs-compat@6.3.3** <br>
**6) importamos en el archivo de servicios:** <br>

```
import {Http, Headers} from '@angular/http';
import 'rxjs/Rx';
...
 constructor(private http:Http) { }
...


```

**7) Llamo a la API, este ejemplo es un HTTP GET** <br>
```
getHeroesAPI(){

  console.log("llama a getHeroes API");

   let header = new Headers({'Content-Type':'application/json'});
   let heroesURL = "http://localhost:8080/heroes";

    return this.http.get(heroesURL, {headers: header})
       .map(res =>{
         console.log(res.json());
         console.log("entro positivo REST getHeroesAPI")
         this.heroes = res.json();
         return res.json();
       }, err => console.log("error: "+err.json()));
   }

```





