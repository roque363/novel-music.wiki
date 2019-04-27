### Instala el plugin oficial de ESLint para html 
``` bash
npm install eslint-plugin-html
```

### Instala el plugin oficial de ESLint para vue
``` bash
npm install eslint-plugin-vue
```

### Modifica el archivo .eslintrc
``` bash
{
  "extends": [
    "standard",
    "plugin:vue/essential"],
  "rules": {
    "no-new":0
  },
  "parserOptions": {
    "ecmaVersion": 2018
  },
  "env": {
    "node": true,
    "es6": true
  },
  "plugins" : ["vue", "html"]
}
```