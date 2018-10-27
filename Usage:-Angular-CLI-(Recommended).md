## Angular CLI usage

Checkout project scaffolding repository to get working example:

https://github.com/meiblorn/ngx-fullpage-scaffolding

or follow steps below to get your own working solution:

1.  Create new project (if you starting from scratch)
```bash
ng new project-name
cd project-name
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

5.  Update scripts section in `.angular-cli.json` with `jquery` and `fullpage.js` modules path
```json
{
  "project": {
    "name": "project-name"
  },
  "apps": [
    {
      "styles": [
        "./node_modules/fullpage.js/dist/fullpage.css" 
      ],
      "scripts": [
        "./node_modules/jquery/dist/jquery.js",
        "./node_modules/fullpage.js/dist/fullpage.js"
      ], 
        
    }
  ]
```

6.  You are done. Run `npm start` and open [http://localhost:4200](http://localhost:4200)! 
    Scroll down, scroll up!
