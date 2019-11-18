EJS partials work like EJS layouts in creating a single fix content on a web page.

-EJS partials can work without the express-ejs-layouts module. EJS partials apply in cases like creating objects like header, footer, div

pass data like: /* GET home page. */
router.get('/', function(req, res, next) {
  res.render('index', {page:'Home', menuId:'home'});
});

insert it like this: <% include partials/spider-chart.ejs %>