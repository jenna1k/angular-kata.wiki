new angular project every 2 days

# movie-list
akita, data, sortby
```js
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

ng g feature movie/movie

CREATE src/app/movie/state/movie.store.ts (382 bytes)
CREATE src/app/movie/state/movie.query.ts (313 bytes)
CREATE src/app/movie/state/movie.service.ts (738 bytes)
CREATE src/app/movie/state/movie.model.ts (208 bytes)
// movie.model.ts
interface Movie (describe Type from database)
// movie.servie.ts
where deal with backend API
constructor() dependency injection

```
