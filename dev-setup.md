# Contributing

My (yzorg) recommendations for contributing to the project.

# Setup

1. install node 8.1+ (I have package.lock, which is an npm 5+ feature, which comes with node 8.0+).
1. install electron 1.7+ globally -- note: 1.7 is in beta at time of writing
1. install typescript globally (newer than 2.4+)

```
npm i -g electron@beta
on mac os, sudo needed 
to avoid access issue - added unsafe-perm attribute
'sudo npm install -g electron@beta --unsafe-perm=true --allow-root' 

npm i -g typescript
```

I plan to have a bootstrap script in the future.