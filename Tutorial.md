This application is a step by step tutorial to creating a simple web application with Angular 2.

# Introduction

In this tutorial we will be creating a simple Angular application that fetches some data and displays it, with filter inputs. The application will also use the Plotly.js library to display a graph using this data.

The data we will use for this tutorial is a list of French ambassadors to foreign countries. The data contains the name, year of appointment and country for each ambassador. The original dataset was provided by the government and can be accessed [here](https://www.data.gouv.fr/fr/datasets/liste-chronologique-des-ambassadeurs-de-france-a-l-etranger-depuis-1945/). The data used in this tutorial was slightly edited for ease of use.

# Prerequisites

To install and use this project you need to have **Node.js** and **npm** installed on your machine. You can install them from [here](http://blog.npmjs.org/post/85484771375/how-to-install-npm). You need to have node **v5.x.x** or higher and npm **3.x.x** or higher. To check which version you are using, run `node -v` and `npm -v` in a terminal window.

We will also be using [Angular-CLI](https://github.com/angular/angular-cli). To install it, run `npm install -g angular-cli@webpack`.

# Initial setup

Starting a new project with Angular can be a painful exercise as you'll have to choose from a slew of options. Angular itself for example has two different versions, Angular 1.x and Angular 2.x.
On top of that, you'll also need to decide on 

* A JavaScript preprocessor : TypeScript, Dart, or plain JavaScript
* A CSS preprocessor : Sass, Less, or none
* A Modules management tool : Webpack or SystemJS
* A Task management tool : gulp, npm, Angular-CLI
* Probably a UI Component framework : Bootstrap, Angular Material ...

So the possibilities are many and the consequences painful. Discussing the benefits of each solution is not within the scope of this tutorial. Let's just accept that we will use Angular 2 with TypeScript, Angular-CLI with Webpack and Bootstrap.

## Checking out the repository

To begin, clone this project's repository 

```
git clone git@github.com:jonasrenault/ambassadeurs.git
```

The master branch of the repository contains just the initial project setup with the options discussed above. To install the project's dependencies, run

```
npm install
```

## Using Angular-CLI

Full documentation on how to use the Angular-CLI is available on the [github page](https://github.com/angular/angular-cli). Here are some of the commands we will use in this tutorial.

### Start a development server

```
ng serve
```

This will start a development server. You can then navigate to **http://localhost:4200/** to see the app. The app will automatically reload when you save any changes to the source files.

### Run unit tests

```
ng test
```

This will run all the unit tests in the project.

### Generate a component

```
ng g component ambassadeurs
````

This command will generate an empty Angular 2 component.

# Step 1: Fetching the data

## Check out the code

If you want to skip ahead and just get the code for this part, checkout the step1 branch from the repository :

```
git checkout -b step1
```

## Create the service class

The project is setup with a file `ambassadeurs.json` which contains the list of ambassadors that we will use for this project. We've also included a class, **Ambassadeur** in the file `ambassadeur.ts` which defines an Ambassadeur object with three fields: **country**, **name** and **year**. Our first task will be to retrieve the data in the json file and format it as an array of Ambassadeur objects.

To retrieve the data, we will make an http request to the server hosting the web app asking for the json file that contains the data. We'll put this in an **AmbassadeurService** which we will be able to inject into any component that needs the data.

To generate a new service class, run

```
ng g service ambassadeurs
```

You can then edit the `ambassadeurs.service.ts` file. To make an http request, we will use Angular's Http service class. To use that service, we have to inject it into the AmbassadeursService class as such:

```javascript
constructor(private http: Http) { }
```

We also add a private field to the **AmbassadeursService** class to store the URL for the request. Since we want to retrieve the contents of the json file, we indicate the path to that file.

```javascript
private ambassadeursUrl = 'app/ambassadeurs.json';
```

We can then add a method to the AmbassadeursService class to retrieve the data. The http get request will be asynchronous so the method will return a **Promise** for an array of **Ambassadeur** objects.

```javascript
getAmbassadeurs(): Promise<Ambassadeur[]> {
  return this.http.get(this.ambassadeursUrl)
             .toPromise()
             .then(response => response.json() as Ambassadeur[])
             .catch(this.handleError);
}

private handleError(error: any): Promise<any> {
  console.error('An error occurred', error); // for demo purposes only
  return Promise.reject(error.message || error);
}
```

Don't forget to add the import statements to make this work :

```javascript
import { Http } from '@angular/http';
import { Ambassadeur } from './ambassadeur';
    
import 'rxjs/add/operator/toPromise';
```

Finally, to make this AmbassadeursService injectable into other components, we need to define a provider for it. Simply edit the `ambassadeurs.module.ts` file and add the following lines :

```javascript
import { AmbassadeursService } from './ambassadeurs.service';

@NgModule({
  ...  
  providers: [AmbassadeursService],
  ...
})
```

## Create a component

We will now create a new component that will use the AmbassadeursService to fetch the data and display it. Generate a new component by running :

```
ng g component ambassadeurs
```

This creates a new **ambassadeurs** folder which contains the files for the **AmbassadeursComponent**. We will start by editing the `ambassadeurs.component.ts` file to inject the AmbassadeursService we created previously. To do that, simply inject it in the constructor

```javascript
constructor(private ambassadeursService: AmbassadeursService) { }
```

and don't forget to import it at the top

```javascript
import { AmbassadeursService } from '../ambassadeurs.service';
```

When we call the **getAmbassadeurs** method of this service, it will return an array of Ambassadeur objects which we want to display in the component. So we will add a new field to the component to store that array.

```javascript
import { Ambassadeur } from '../ambassadeur';
...

export class AmbassadeursComponent implements OnInit {

  ambassadeurs: Ambassadeur[];
  ...
```
Finally, all we need to do is call the getAmbassadeurs method when the component is initiated

```javascript
ngOnInit() {
  this.getAmbassadeurs();
}

getAmbassadeurs(): void {
  this.ambassadeursService
      .getAmbassadeurs()
      .then(ambassadeurs => {
        this.ambassadeurs = ambassadeurs;
      });
}
```

### Edit the template

The Ambassadeurs component specifies a `templateUrl: './ambassadeurs.component.html'` which is an html fragment that will be managed by this component. In order to display the list of ambassadors, we must modify this fragment

```html
<div class="container">

  <ul class="list-group ambassadeurs">
    <li *ngFor="let ambassadeur of ambassadeurs" class="list-group-item">
      <span class="name">{{ambassadeur.name}}</span>
      <span class="detail">{{ambassadeur.year}} - {{ambassadeur.country}}</span>
    </li>
  </ul>

</div> <!-- /container -->
```

He we are simply using a for loop on the ambassadeurs field of the component. Once the field gets populated, the html fragment will update and create a list item for each Ambassadeur object.

### Instantiate the component

To be able to instantiate the **AmbassadeursComponent**, we must first make sure that it is available in the ambassadeurs module. 

```javascript
import { AmbassadeursComponent } from './ambassadeurs/ambassadeurs.component';
...

@NgModule({
  declarations: [
    AppComponent,
    AmbassadeursComponent
  ],
  ...
}
```

Once we've declared our component, we can simply edit the AppComponent's template to include the AmbassadeursComponent. Edit the `app.component.html` file

```html
<app-ambassadeurs></app-ambassadeurs>
```

That <app-ambassadeurs> tag is defined in the AmbassadeursComponent decorator :

```javascript
@Component({
  selector: 'app-ambassadeurs',
  ...
```

If you start the application you should now see the list of ambassadors displayed on the page.


# Step 2: Filtering the list

## Check out the code

If you want to skip ahead and just get the code for this part, checkout the step2 branch from the repository :

```
git checkout -b step2
```

## A note on the absence of filter in Angular 2

With Angular 1, filtering an array of objects to be displayed was made easy with the `filter` directive. For performance reasons, the Angular 2 team chose not to implement those in the new version of Angular. A detailed explanation is available in the [docs](https://angular.io/docs/ts/latest/guide/pipes.html#!#no-filter-pipe).

## Add the filter inputs

At this point, we need to modify the Ambassadeur's component to include some input elements for the user to type in some filters. Again, there are different ways to do this as forms are a big part of web applications and Angular2 has lots of options for managing them. For this example we'll use Angular's **ReactiveFormsModule** which gives us the option of adding a debounce time to the inputs. We also won't use a specific pipe for this, but instead implement the filtering logic in the component itself.

Go ahead and modify `ambassadeurs.component.html` to add the following bit:

```html
<form class="form-filter">
  <h3 class="form-signin-heading">Filter list</h3>
  <input type="text" class="form-control" placeholder="Name" autofocus [value]="filter.name" [formControl]="nameControl">
  <input type="text" class="form-control" placeholder="Country" [value]="filter.country" [formControl]="countryControl">
  <input type="number" maxlength="4" min="0" class="form-control" placeholder="Year" [value]="filter.year" [formControl]="yearControl">
</form>
```

We've added 3 input fields for the name, year and country. Each input has its value linked to a field on the filter variable. Each input is also linked to a formControl object. We need to add these variables to the component's controller. So modify `ambassadeurs.component.ts` to add them :

```javascript
filter: Ambassadeur = {name: '', country: '', year:null};
nameControl = new FormControl();
countryControl = new FormControl();
yearControl = new FormControl();
```

Also add the import statement for the FormControl class: 

```javascript
import { FormControl } from '@angular/forms';
```

The FormControl class depends on the ReactiveFormsModule of Angular. Therefore it's necessary to include this module in our own `app.module.ts`:

```javascript
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

...

imports: [
  BrowserModule,
  FormsModule,
  ReactiveFormsModule,
  HttpModule
]
```

## Add the filter logic to the component

We can use the **FormControl** objects to watch for value changes from the user and call a filter function. But we don't want to overcharge the application by filtering every time the user types on a key. So we add a debounce value to wait a bit until the user has stopped typing before filtering the list.

Add the following import to `ambassadeurs.component.ts` :

```javascript
import 'rxjs/add/operator/debounceTime';
```

and update the **ngOnInit** method as such:

```javascript
ngOnInit() {
  this.getAmbassadeurs();
  this.countryControl.valueChanges.debounceTime(300).subscribe(newValue => {
    this.filter.country = newValue;
    this.doFilter();
  });
  this.yearControl.valueChanges.debounceTime(300).subscribe(newValue => {
    this.filter.year = newValue;
    this.doFilter();
  });
  this.nameControl.valueChanges.debounceTime(300).subscribe(newValue => {
    this.filter.name = newValue;
    this.doFilter()
  });
}
```

The change listeners that we're setting up on the **FormControls** are calling a method doFilter which is in charge of filtering the list of ambassadors. Add the following doFilter method to the **AmbassadeursComponent**:

```javascript
doFilter(): void {
  const nameFilter = this.filter.name ? this.filter.name.toLowerCase() : null;
  const countryFilter = this.filter.country ? this.filter.country.toLowerCase() : null;
  this.filteredAmbassadeurs = this.ambassadeurs.filter(element => {
    return (!nameFilter || element.name.toLowerCase().indexOf(nameFilter) !== -1) && (!countryFilter || element.country.toLowerCase().indexOf(countryFilter) !== -1) && (!this.filter.year || element.year === this.filter.year);
  });
}
```

This method produces a filtered array of ambassadeur objects and stores it on the filteredAmbassadeurs field of the component. Add this field declaration as well:

```javascript
filteredAmbassadeurs: Ambassadeur[];
```

Lastly, we need to call the doFilter method when we receive the list of ambassadors. Update the getAmbassadeurs method:

```javascript
getAmbassadeurs(): void {
  this.ambassadeursService
      .getAmbassadeurs()
      .then(ambassadeurs => {
        this.ambassadeurs = ambassadeurs;
        this.doFilter();
      });
}
```

### Change the list in the template

Because we now want to display the filtered list and not the original one, we must change the `ambassadeurs.component.html` template to update the **ngFor** directive:

```html
<li *ngFor="let ambassadeur of filteredAmbassadeurs" class="list-group-item">
```


# Step 3: Display a chart

## Check out the code

If you want to skip ahead and just get the code for this part, checkout the step3 branch from the repository :

```
git checkout -b step3
```

## Add the Plotly library

We'll use the Plotly.js library to display a chart. Download the library and save it as a dependency:

```bash
npm install plotly.js --save
```

You'll need to modify angular-cli.json to tell it to include the plotly.js script file as well :

```javascript
"scripts": [
      "../node_modules/jquery/dist/jquery.js",
      "../node_modules/tether/dist/js/tether.js",
      "../node_modules/bootstrap/dist/js/bootstrap.js",
      "../node_modules/plotly.js/dist/plotly.js"
 ],
```

## Update the AmbassadeursService class

Add the following method to the AmbassadeursService class which contains logic to display the chart:

```javascript
  drawChart(items: Ambassadeur[]): void {
    const byYear = items.reduce((res, item) => {
      res[item.year] = res[item.year] || {count: 0, particule: 0};
      res[item.year].count ++;
      const name = item.name.toLowerCase();
      if (name.indexOf('de ') !== -1 || name.indexOf("d' ") !== -1 || name.indexOf('du ') !== -1) {
        res[item.year].particule++;
      }
      return res;
    }, {});

    const trace = {
      x: [],
      y: [],
      mode: 'markers',
      type: 'scatter'
    };

    for (const year in byYear) {
      if (byYear.hasOwnProperty(year)) {
        trace.x.push(year);
        trace.y.push(byYear[year].particule * 100.0 / byYear[year].count);
      }
    }

    Plotly.newPlot('graphContainer', [trace]);

  }
```

## Update the Ambassadeurs Component

We have to do two things. First, update the template to include a container for the graph: 

```html
<div class="card">
  <h3 class="card-header">Proportion d'ambassadeurs à particule par année de nomination</h3>
  <div class="card-block">
    <div id="graphContainer"></div>
  </div>
</div>
```

Then update the controller to call the drawChart method on the AmbassadeursService:

```javascript
doFilter(): void {
  ...
  this.filteredAmbassadeurs = this.ambassadeurs.filter(element => {
      ...
  });
  this.ambassadeursService.drawChart(this.filteredAmbassadeurs);
}
```