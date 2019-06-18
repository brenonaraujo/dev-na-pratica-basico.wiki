Objetivo desse estudo
---
* [Criar um projeto angular CLI e se comunicar com o backend helloWorld G7](#criando-o-projeto);
* [Criar um serviço para se comunicar com o endpoint cliente](./criando-servicos);
* [Criar uma feature main contendo um formulário com um input reativo](./criando-implementacoes);
* [Usar gerador de frontend utilizando ed.json como base](#).

## Criando o projeto
Para desenvolvimento frontend necessitamos das seguintes instalações:

### Verificando instalações
1. node --version
2. ng -v

### Links dos instaladores
1. https://nodejs.org/en/
2. npm install -g @angular/cli@6.1.1
3. npm i -g @seniorsistemas/frontend-generator
4. https://code.visualstudio.com/download

### Comando de criação do projeto
```
ng new senior-dev-na-pratica
```

### Start do projeto
Acessar pasta “cd senior-dev-na-pratica” e executar o comando a baixo para testar o ambiente de desenvolvimento.
```
ng serve -o
```

### Ajustando o server start
Agora vamos alterar nosso servidor de start em develop para que possamos captar o token da Senior com facilidade seguindo os seguinte passos:

1. Alterar o arquivo `package.json` devido as bibliotecas da senior não suportarem ainda angular 7;

```
{
  "name": "senior-dev-na-pratica",
  "version": "0.0.0",
  "scripts": {
    "start": "node server.js",
    "build": "ng build --prod",
    "build:stats": "npm run build -- --stats-json && npx webpack-bundle-analyzer dist/stats.json",
    "test": "ng test --watch=false",
    "test:dev": "ng test",
    "test:coverage": "ng test --watch=false --code-coverage && npx http-server coverage -o",
    "lint": "ng lint",
    "e2e": "ng e2e"
  },
  "private": true,
  "project": {
    "app": "pedidos",
    "domain": "varejo",
    "service": "pedidos"
  },
  "keywords": [
    "ES8",
    "JavaScript",
    "TypeScript",
    "Angular",
    "Senior"
  ],
  "dependencies": {
    "@angular/animations": "^6.1.0",
    "@angular/common": "^6.1.0",
    "@angular/compiler": "^6.1.0",
    "@angular/core": "^6.1.0",
    "@angular/forms": "^6.1.0",
    "@angular/http": "^6.1.0",
    "@angular/platform-browser": "^6.1.0",
    "@angular/platform-browser-dynamic": "^6.1.0",
    "@angular/router": "^6.1.0",
    "core-js": "^2.5.4",
    "@ngrx/core": "^1.2.0",
    "@ngrx/store": "^6.1.0",
    "@ngx-translate/core": "~10.0.2",
    "@ngx-translate/http-loader": "~3.0.1",
    "@seniorsistemas/angular-components": "~8.5.0",
    "@seniorsistemas/platform-components": "1.0.3",
    "@seniorsistemas/primeng-theme": "~4.1.3",
    "@seniorsistemas/senior-platform-data": "~2.0.2",
    "babel-polyfill": "^6.26.0",
    "classlist.js": "^1.1.20150312",
    "font-awesome": "~4.7.0",
    "json-cycle": "~1.3.0",
    "moment": "~2.22.2",
    "ng2-currency-mask": "~5.3.1",
    "primeng": "~6.1.4",
    "quill": "^1.3.6",
    "rxjs": "~6.2.2",
    "rxjs-compat": "~6.2.2",
    "web-animations-js": "^2.3.1",
    "zone.js": "~0.8.26"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "~0.7.0",
    "@angular/cli": "~6.1.1",
    "@angular/compiler-cli": "^6.1.0",
    "@angular/language-service": "^6.1.0",
    "@types/jasmine": "~2.8.6",
    "@types/jasminewd2": "~2.0.3",
    "@types/node": "~8.9.4",
    "codelyzer": "~4.2.1",
    "jasmine-core": "~2.99.1",
    "jasmine-spec-reporter": "~4.2.1",
    "karma": "~1.7.1",
    "karma-chrome-launcher": "~2.2.0",
    "karma-coverage-istanbul-reporter": "~2.0.0",
    "karma-jasmine": "~1.1.1",
    "karma-jasmine-html-reporter": "^0.2.2",
    "protractor": "~5.3.0",
    "ts-node": "~5.0.1",
    "tslint": "~5.9.1",
    "typescript": "~2.7.2"
  }
}

```
2. Instalar as novas dependencias com o comando  `npm i`;
3. Criar um arquivo `server.js` na raiz do projeto, mesmo diretório do `package.json`;
4. Adicionar o conteudo abaixo no `server.js`;

```
const os = require("os");
const cli = require("@angular/cli").default;

const HOST = `${os.hostname().toLowerCase()}.interno.senior.com.br`;
cli({ cliArgs: ["serve", "--open", "--host", HOST, "--port", "0", ...process.argv.slice(2)] });

```

### Adicionando font-awesome
Para os icones funcionarem necessitamos adicionar a dependencia no arquivo `angular.json` na `linha 26`.

```
"styles": [
              "node_modules/font-awesome/css/font-awesome.min.css",
              "src/styles.css"
            ],
```

### Ajustando tsconfig
Estamos ajustando o tsconfig para ter alguns alies de auxilio.
```
{
    "compileOnSave": false,
    "compilerOptions": {
        "baseUrl": "./",
        "outDir": "./dist/out-tsc",
        "sourceMap": true,
        "declaration": false,
        "moduleResolution": "node",
        "emitDecoratorMetadata": true,
        "experimentalDecorators": true,
        "noImplicitAny": true,
        "suppressImplicitAnyIndexErrors": true,
        "target": "es5",
        "typeRoots": ["node_modules/@types"],
        "lib": ["es2017", "dom"],
        "paths": {
            "~root/*": ["./*"],
            "~e2e/*": ["e2e/*"],
            "~src/*": ["src/*"],
            "~app/*": ["src/app/*"],
            "~core/*": ["src/app/core/*"],
            "~features/*": ["src/app/features/*"],
            "~shared/*": ["src/app/shared/*"],
            "~static/*": ["src/static/*"],
            "~environments/*": ["src/environments/*"]
        },
        "module": "commonjs"
    }
}
```

### Configuramos o `tslint.json` para o padrão senior

```
{
    "rulesDirectory": ["node_modules/codelyzer"],
    "rules": {
        "arrow-return-shorthand": true,
        "callable-types": true,
        "class-name": true,
        "comment-format": [true, "check-space"],
        "deprecation": {
            "severity": "warn"
        },
        "eofline": true,
        "forin": true,
        "import-blacklist": [true, "rxjs/Rx"],
        "import-spacing": true,
        "indent": [true, "spaces"],
        "interface-over-type-literal": true,
        "label-position": true,
        "max-line-length": { "severity": "warning", "options": [140] },
        "member-access": false,
        "member-ordering": [
            true,
            {
                "order": ["static-field", "instance-field", "static-method", "instance-method"]
            }
        ],
        "no-arg": true,
        "no-bitwise": true,
        "no-console": [true, "log", "debug", "time", "timeEnd", "trace"],
        "no-construct": true,
        "no-debugger": true,
        "no-duplicate-super": true,
        "no-empty": false,
        "no-empty-interface": true,
        "no-eval": true,
        "no-inferrable-types": false,
        "no-misused-new": true,
        "no-non-null-assertion": true,
        "no-shadowed-variable": true,
        "no-string-literal": false,
        "no-string-throw": true,
        "no-switch-case-fall-through": true,
        "no-trailing-whitespace": true,
        "no-unnecessary-initializer": true,
        "no-unused-expression": true,
        "no-unused-variable": true,
        "no-use-before-declare": true,
        "no-var-keyword": true,
        "object-literal-sort-keys": false,
        "one-line": [true, "check-open-brace", "check-catch", "check-else", "check-whitespace"],
        "prefer-const": true,
        "radix": true,
        "semicolon": [true, "always"],
        "typedef-whitespace": [
            true,
            {
                "call-signature": "nospace",
                "index-signature": "nospace",
                "parameter": "nospace",
                "property-declaration": "nospace",
                "variable-declaration": "nospace"
            }
        ],
        "unified-signatures": true,
        "variable-name": false,
        "whitespace": [true, "check-branch", "check-decl", "check-operator", "check-separator", "check-type"],
        "no-output-on-prefix": true,
        "use-input-property-decorator": true,
        "use-output-property-decorator": true,
        "use-host-property-decorator": true,
        "no-input-rename": true,
        "no-output-rename": true,
        "use-life-cycle-interface": true,
        "use-pipe-transform-interface": true,
        "component-class-suffix": true,
        "directive-class-suffix": true
    }
}

```
### Criando arquivo environment padrão
Agora temos que criar um arquivo na pasta `src/environments/environment.default.ts` com o seguinte conteudo:

```
// @ts-ignore
import * as project from "~root/package.json";

export const environment: any = {
    production: false,
    version: (project as any).version,
    name: (project as any).name,
    project: (project as any).project,
    ignorePermissions: false,
};

```

Logo após alteramos o `src/environments/environment.prod.ts` 

```
import { environment as def } from "~environments/environment.default";

export const environment: any = {
    ...def,
    production: true,
};

```

e também o `src/environments/environment.ts` 

```
import { environment as def } from "~environments/environment.default";

export const environment: any = {
    ...def,
    production: false,
};

```

### Criando módulos
Criando módulos da arquitetura do projeto.
```
ng generate module shared --spec=false 
ng g m features --spec=false -m=app
ng g m core --spec=false --module=app
```

### Adicionando as dependências novas
Agora vamos adicionar as dependências que estalamos nos appModule, `src/app/app.module.ts`

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';
import { FeaturesModule } from './features/features.module';
import { CoreModule } from './core/core.module';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { PreloadAllModules, RouterModule } from '@angular/router';
import { HttpClientModule } from '@angular/common/http';
import { BreadcrumbModule, CyclicJsonInterceptorModule, HttpInterceptorModule } from '@seniorsistemas/angular-components';
import { GrowlModule } from 'primeng/growl';
import { MessageService } from 'primeng/api';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    BrowserAnimationsModule,
    RouterModule.forRoot([], { paramsInheritanceStrategy: 'always', preloadingStrategy: PreloadAllModules, useHash: true }),
    HttpClientModule,
    HttpInterceptorModule,
    CyclicJsonInterceptorModule,
    BreadcrumbModule,
    GrowlModule,
    FeaturesModule,
    CoreModule,
  ],
  providers: [MessageService],
  bootstrap: [AppComponent]
})
export class AppModule { }


```

### Organizando o app.component.ts
Agora vamos deletar os seguintes arquivos:
`src/app/app.component.css`, `src/app/app.component.html`, `src/app/app.component.spec.ts` e alterar o `src/app/app.component.ts`

```
import { Component, OnInit } from "@angular/core";
import { MessageService } from "primeng/components/common/messageservice";
import { Message } from "primeng/components/common/api";

@Component({
  selector: "app-root",
  template: `
            <p-growl [(value)]="msgs"></p-growl>
            <div class="sds-container">
            <s-breadcrumb></s-breadcrumb>
                <router-outlet></router-outlet>
            </div>
        `,
})
export class AppComponent implements OnInit {
  public msgs: Message[] = [];

  constructor(private messageService: MessageService) {}

  public ngOnInit() {
    this.messageService.messageObserver.subscribe(this.onMessageAdded);
  }

  public onMessageAdded(msg: Message) {
    if (!this.msgs) this.msgs = [];
    this.msgs.push(msg);
  }
}

```

### Alterando arquivo shared
Vamos adicionar os modulos compartilhados

```
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { ReactiveFormsModule, FormsModule } from "@angular/forms";
import { CurrencyMaskModule } from "ng2-currency-mask";
import { TranslateModule } from "@ngx-translate/core";
import {
    CustomFieldsModule,
    ControlErrorsModule,
    EmptyStateModule,
    LookupModule,
    DynamicFormModule,
    TokenListModule,
} from "@seniorsistemas/angular-components";
import { PanelModule } from "primeng/panel";
import { InputTextModule } from "primeng/inputtext";
import { ButtonModule } from "primeng/button";
import { CheckboxModule } from "primeng/checkbox";
import { TableModule } from "primeng/table";
import { ConfirmDialogModule } from "primeng/confirmdialog";
import { CalendarModule } from "primeng/calendar";
import { DropdownModule } from "primeng/dropdown";
import { TabViewModule } from "primeng/tabview";
import { SharedModule as PrimeSharedModule } from "primeng/shared";

@NgModule({
    exports: [
        FormsModule,
        ReactiveFormsModule,
        CommonModule,
        CurrencyMaskModule,
        TranslateModule,
        CustomFieldsModule,
        ControlErrorsModule,
        EmptyStateModule,
        LookupModule,
        DynamicFormModule,
        TokenListModule,
        PanelModule,
        InputTextModule,
        ButtonModule,
        CheckboxModule,
        TableModule,
        ConfirmDialogModule,
        CalendarModule,
        DropdownModule,
        TabViewModule,
        PrimeSharedModule,
    ],
})
export class SharedModule {}

```

### Incluindo Tema da Senior
No arquivo `src/styles.scss` vamos incluir o seguinte código.

```
@import "~primeng/resources/primeng.min.css";
@import "~@seniorsistemas/primeng-theme/dist/theme.min.css";

.ui-paginator .ui-paginator-right-content {
    margin-left: auto;
}
```

### Testando novo servidor
Agora vamos testar se tudo esta funcionando.
1. Para o servidor caso já esteja rodando;
2. Executar `npm start`;

[Avançando - criando os serviços](./criando-servicos)