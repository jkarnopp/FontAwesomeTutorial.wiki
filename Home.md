# 1. Creating the Ionic 5 App
First of all, let’s create our Ionic app in which we will later integrate the Font-Awesome library. If you already have an app created, of course, you can just skip this step.

We will create a blank app so we are not distracted by a menu or a tab. To do this, just execute this command :
```
ionic start FontAwesomeTutorial blank
```
Select “Angular” as the framework to use and “Yes” for Capacitor to target native Android and iOs.
Then execute this command to make sure your blank app is working :
```
cd FontAwesomeTutorial 
ionic serve
```
If everything is working, your app should be displayed in a new tab in your default browser.
You can now open your project folder in your preferred code editor. In my case, it’s Visual Studio Code.
Perfect! Let’s integrate Font-Awesome now.

# 2. Integrating Font-Awesome
Let’s dig into the main part of this article: the Font-Awesome integration. The very first thing to do is to **install the Font-Awesome library** including the different icon packs using npm.

Make sure you are still in your Ionic project folder and execute these commands :
```
npm i @fortawesome/angular-fontawesome
npm i @fortawesome/fontawesome-svg-core
npm i @fortawesome/free-solid-svg-icons
npm i @fortawesome/free-regular-svg-icons
npm i @fortawesome/free-brands-svg-icons
```
If everything is OK, we can import them into our project. To do that, open the file **src/app/app.module.ts** in your code editor and add these lines below the already existing imports :
```
import { FontAwesomeModule, FaIconLibrary } from '@fortawesome/angular-fontawesome';
import { fas } from '@fortawesome/free-solid-svg-icons'
import { far } from '@fortawesome/free-regular-svg-icons'
import { fab } from '@fortawesome/free-brands-svg-icons'
```

This actually tells Ionic that you want to use the Font-Awesome library into your project.

Now, we need to make sure these libraries are added in our AppModule class : we can do this by adding a constructor that will reference the FaIconLibrary :
```typescript
export class AppModule {

	constructor(library: FaIconLibrary) { 
		library.addIconPacks(fas, fab, far);
	}

}
```
And finally for this file, don’t forget to import the FontAwesomeModule after the AppRoutingModule, just like this:
```typescript
imports: [BrowserModule, IonicModule.forRoot(), AppRoutingModule, FontAwesomeModule]
```

If you have well followed this article until now, your app.module.ts file should now look like this :

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { RouteReuseStrategy } from '@angular/router';

import { IonicModule, IonicRouteStrategy } from '@ionic/angular';
import { SplashScreen } from '@ionic-native/splash-screen/ngx';
import { StatusBar } from '@ionic-native/status-bar/ngx';

import { AppComponent } from './app.component';
import { AppRoutingModule } from './app-routing.module';

import { FontAwesomeModule, FaIconLibrary } from '@fortawesome/angular-fontawesome';
import { fas } from '@fortawesome/free-solid-svg-icons'
import { far } from '@fortawesome/free-regular-svg-icons'
import { fab } from '@fortawesome/free-brands-svg-icons'

@NgModule({
	declarations: [AppComponent],
	entryComponents: [],
	imports: [BrowserModule, IonicModule.forRoot(), AppRoutingModule, FontAwesomeModule],
	providers: [
		StatusBar,
		SplashScreen,
		{ provide: RouteReuseStrategy, useClass: IonicRouteStrategy }
	],
	bootstrap: [AppComponent]
})
export class AppModule {

	constructor(library: FaIconLibrary) { 
		library.addIconPacks(fas, fab, far);
	}

}
```
We have finished with the app.module.ts. Now, let’s actually use FontAwesome in our pages!

If you started a new project like me, you should have a “home” page created by default. We will use it to show your Font-Awesome icons.

First, let’s import the library in the module of our page, in the file **src/app/home/home.module.ts**

```typescript
import { FontAwesomeModule } from '@fortawesome/angular-fontawesome'
```

… and add it to the list of NgModules, after IonicModule for example :

```typescript
@NgModule({
  imports: [
    CommonModule,
    FormsModule,
    IonicModule,
    FontAwesomeModule,
    RouterModule.forChild([
      {
        path: '',
        component: HomePage
      }
    ])
  ],
  declarations: [HomePage]
})
export class HomePageModule {}
```

Good. We can finally write some HTML with some Font-Awesome icons!

Open the file **src/app/home/home.page.html** and use this HTML tag to call your icons:
```html
<fa-icon icon="home"></fa-icon>
```
Of course, you can replace “home” by the icon name you want from the list of free icons on Font Awesome.

Now, if you execute your project again using:
```
ionic serve
```
… this is what you should see :
Image for post

That’s it! You can now use any Font Awesome icon in your Ionic 5 project!

Copied from: [medium.com](https://medium.com/@fraxool/add-font-awesome-to-your-ionic-5-app-the-step-by-step-guide-809287065e0c)
