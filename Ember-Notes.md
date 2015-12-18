## Get Started
### Ember Init
    npm install -g ember-cli // install ember command line
    ember new my_app         // initialize an ember app

### Add a route
    ember g route about
  `app/route.js`
  ````javascript
  Router.map(function() {
    this.route('about');
  });
  ````