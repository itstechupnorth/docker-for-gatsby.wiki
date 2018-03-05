# Gatsby Develop Mode Workflow

How to run Gatsby in interactive develop mode within the docker

## Prerequisites
* Open a terminal for [[Daily Development|DailyDevelopment]]

## Recipe

### Run gatsby develop 

Run ```gatsby develop --host 0.0.0.0``` at the container terminal to serve from all ports then take note of the IP addresses. 

```bash
bash-4.4$ gatsby develop --host 0.0.0.0
success delete html and css files from previous builds — 0.055 s
success open and validate gatsby-config.js — 0.006 s
success copy gatsby files — 0.017 s
success onPreBootstrap — 0.014 s
success source and transform nodes — 0.019 s
success building schema — 0.119 s
success createLayouts — 0.009 s
success createPages — 0.001 s
success createPagesStatefully — 0.026 s
success onPreExtractQueries — 0.001 s
success update schema — 0.065 s
success extract queries from components — 0.062 s
success run graphql queries — 0.046 s
success write out page data — 0.004 s
success write out redirect data — 0.001 s
success onPostBootstrap — 0.001 s

info bootstrap finished - 2.808 s

 DONE  Compiled successfully in 2678ms                                                                                                                                     14:50:48


You can now view techupnorth.ltd in the browser.

  Local:            http://0.0.0.0:8000/
  On Your Network:  http://172.17.0.3:8000/

View GraphiQL, an in-browser IDE, to explore your site's data and schema

  http://0.0.0.0:8000/___graphql

Note that the development build is not optimized.
To create a production build, use gatsby build

 WAIT  Compiling...                                                                                                                                                        14:50:48

 DONE  Compiled successfully in 213ms      
```

### Open Browser

Note ```On Your Network:  http://172.17.0.3:8000/``` and open this link in <a href='https://www.wikidata.org/wiki/Q777' rel='tag'>Google Chrome</a> (recommended for <a href='https://reactjs.org/' rel='tag'>React</a> development).