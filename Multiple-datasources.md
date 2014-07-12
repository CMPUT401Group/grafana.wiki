Replace graphiteUrl setting in config.js with datasources, example: 

```js
 
 // graphiteUrl: 'do not use',
 datasources: {
   data_center_us: { type: 'graphite',  url: 'http://<graphite_url>',  default: true },
   data_center_eu: { type: 'graphite',  url: 'http://<graphite_url>' }
 },
 
```

Then you should be able to select datasource in the general tab in the graphite panel settings:
![](http://grafana.org/assets/img/multiple_datasources.png)

The multiple datasource list is now on the query editor directly next to the "Add query" button.
