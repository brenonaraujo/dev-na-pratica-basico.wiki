Criando os primeiros serviços
---


### Criando um serviço base
Agora vamos criar um serviço base para estendermos ele em cada novo service.
```
ng generate service /core/entities/cliente/cliente --spec=false
```

### Criando o serviço
Agora vamos criar o serviço onde iremos se comunicar com o endpoint cliente.
```
ng generate module /core/entities/cliente --spec=false --module=core
ng generate service /core/entities/entity-service --spec=false

``` 

### Alterando o conteudo do nosso serviço base `entity-service.service.ts`

```
import { HttpParams, HttpClient } from "@angular/common/http";
import { MessageService } from "primeng/components/common/messageservice";
import { SortMeta } from "primeng/components/common/api";
import { throwError } from "rxjs";
import { catchError, map } from "rxjs/operators";
import { environment } from "~environments/environment";

export class EntityService<T> {
    constructor(protected http: HttpClient, protected messageService: MessageService, protected entityUrl: string) {
        this.http = http;
        this.messageService = messageService;
        this.entityUrl = entityUrl;

        this.defaultCatch = this.defaultCatch.bind(this);
    }

    public getListQueryParams(listParams: ListParams) {
        const { page = 0, size = 10, sort = [], filterQuery = "", displayFields = [] } = listParams;

        let params = new HttpParams();
        params = params.append("size", String(size));
        params = params.append("offset", String(page));

        if (sort && sort.length) {

            const paramsSort = sort
                .map(s => {
                    let order = "";
                    if (s.order === 1) order = " asc";
                    else if (s.order === -1) order = " desc";
                    return s.field ? `${s.field}${order}` : null;
                })
                .join(", ");

            if (paramsSort) {
                params = params.append("orderby", paramsSort);
            }
        }

        if (filterQuery) params = params.append("filter", filterQuery);

        if (displayFields && displayFields.length) {
            params = params.append("displayfields", displayFields.join());
        }

        return params;
    }

    public defaultCatch() {
        return catchError((err: any) => {
            if (err) {
                const summary = err.status ? String(err.status) : "Error";
                const detail = (err.error && err.error.message) || err.statusText || err.message || "Error";

                this.messageService.add({
                    severity: "error",
                    summary,
                    detail,
                });
            }

            return throwError(err);
        });
    }

    public list(listParams: ListParams) {
        return this.http.get<T[]>(this.entityUrl, { params: this.getListQueryParams(listParams) }).pipe(this.defaultCatch());
    }

    public get(id: any) {
        return this.http.get<T>(`${this.entityUrl}/${id}`).pipe(this.defaultCatch());
    }

    public insert(entity: T) {
        return this.http.post<T>(`${this.entityUrl}`, entity).pipe(this.defaultCatch());
    }

    public update(id: any, entity: T) {
        return this.http.put<T>(`${this.entityUrl}/${id}`, entity).pipe(this.defaultCatch());
    }

    public delete(id: any) {
        return this.http.delete<T>(`${this.entityUrl}/${id}`).pipe(this.defaultCatch());
    }

    public request(method: string, id?: any, data?: any) {
        const url = id ? `${this.entityUrl}/${id}` : `${this.entityUrl}`;
        const options = data ? { body: data } : {};
        return this.http.request(method, url, options);
    }

    public getEnumeration(enumeration: string) {
        return this.getEnumerations([enumeration]);

    }

    public getEnumerations(enumeration: any[]) {
        return this.http
            .post(`${environment.project.domain}/${environment.project.service}/queries/enumInformation`, { names: enumeration })
            .pipe(
                this.defaultCatch(),
                map((payload: any) => {
                    const results = payload.results[0];
                    const itens = results.items;
                    const returnValues: any[] = [];
                    itens.map((val: any) => {
                        returnValues.push({ "label": val.value, "value": val.key });
                    });
                    return returnValues;
                })
            );

    }
}

export interface ListParams {
    page?: number;
    size?: number;
    sort?: SortMeta[];
    filterQuery?: string;
    displayFields?: string[];
    filterData?: object;
}

```

### Adicionando service no provider
No arquivo de module `/senior-dev-na-pratica/src/app/core/entities/cliente/cliente.module.ts` adicionar  o providers o serviço que criamos.

```
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import {ClienteService} from '~core/entities/cliente/cliente.service';

@NgModule({
  imports: [
    CommonModule
  ],
  declarations: [],
  providers: [ClienteService]
})
export class ClienteModule { }

```

### Criando o cliente.dto.ts
Para termos uma arquitetura confiável temos que criar um dto para sempre que trafegarmos dados para o backend ou vice versa, tenha um contrato confiável seguindo os passos abaixo:

1. Criar um aquivo com nome `src/app/core/entities/cliente/cliente.dto.ts`;
2. Adicionar o conteúdo dentro dele:

```
import * as moment from "moment";

export class Cliente {
    public id?: string;
    public nome: string;
    public dataNascimento: Date;
    public creditoHabilitado?: boolean = false;
    public cpf: string;
    public idFoto?: string;
    public custom?: any;

    public static fromDto(clienteDto: ClienteDto): Cliente {
        const model: any = { ...clienteDto };

        model.dataNascimento = model.dataNascimento && moment(model.dataNascimento).toDate();

        return model as Cliente;
    }

    public static toDto(cliente: Cliente): ClienteDto {
        const dto: any = { ...cliente };

        dto.dataNascimento = dto.dataNascimento && moment(dto.dataNascimento).format("YYYY-MM-DD");

        return dto;
    }
}

export interface ClienteDto {
    id?: string;
    nome: string;
    dataNascimento: string;
    creditoHabilitado?: boolean;
    cpf: string;
    idFoto?: string;
    custom?: any;
}

```

### Ajustando serviço cliente
Adicionar o conteúdo do nosso serviço no arquivo `src/app/core/entities/cliente/cliente.service.ts` conforme abaixo:

```
import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { MessageService } from "primeng/components/common/messageservice";

import { ClienteDto } from "~core/entities/cliente/cliente.dto";
import { EntityService } from "~core/entities/entity-service.service";
import { environment } from '~environments/environment';

@Injectable()
export class ClienteService extends EntityService<ClienteDto> {
  constructor(protected http: HttpClient, protected messageService: MessageService) {
    super(http, messageService, `${environment.project.domain}/${environment.project.service}/entities/cliente`);
  }
}

```

[Avançando - Criando implementações](./criando-implementacoes)