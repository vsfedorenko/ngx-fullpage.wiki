## AngularClass/angular2-webpack-starter usage

1.  Create new project (if you starting from scratch)
```bash
git clone --depth 1 https://github.com/angularclass/angular2-webpack-starter.git project-name
cd project-name
npm install
```

2.  Install ngx-fullpage
```bash
npm install ngx-fullpage
```

3.  Import `MnFullpageModule` module 
```typescript
// ... Other imports ...
import { MnFullpageModule } from 'ngx-fullpage';


@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    MnFullpageModule.forRoot() // Don't forget to call .forRoot() static method
  ],
  providers: [],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

4.  Update `app.component.html` template
```html
<div mnFullpage>
  <div class="section welcome-section fp-section fp-table">
    <div class="fp-tableCell">
      1
    </div>
  </div>
  <div class="section welcome-section fp-section fp-table">
    <div class="fp-tableCell">
      2
    </div>
  </div>
  <div class="section welcome-section fp-section fp-table">
    <div class="fp-tableCell">
      3
    </div>
  </div>
</div>
```

5.  Import `jquery` and `fullpage.js` in the `vendors.module.ts` file.
```typescript
import 'jquery';
import 'fullpage.js';
```
