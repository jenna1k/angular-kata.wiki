new angular project every 2 days

# movie-list
akita, data, sortby
```
ng new movie-list
// use material classname
ng generate module movie // module folder in src/app/
ng generate component movie/home
// inside of movie module
// import & @ngModule({declarations:[...]})

//tslint.json
{"component-selector": [
      true,
      "element",
      ["app", "movie"], // add "movie"
      "kebab-case"
    ],}

// home.component.ts & search & item
@Component({
  selector: 'movie-home&search&item', ...})

// add akita
ng add @datorama/akita
// update angular.json at schematics
 "schematics": {
        "@datorama/akita:component": {
          "style": "scss"
        }
```
