Implementações
---
Agora vamos criar os módulos para implementar a navegação e o nosso crud para o cliente.

```
ng g m /features/main --spec=false --routing=true -m=features
ng g m /features/cliente --spec=false --routing=true -m=features
```

### Criando componentes de cada feature.
```
ng g c /features/main --spec=false -m
```

### Importando o shared
Agora precisamos importar o modulo shared para usar os módulos compartilhados.

```
import { SharedModule } from '~shared/shared.module'
```

- Alterar o `src/app/features/main/main.module.ts` adicionando em imports `SharedModule`
- Alterar o `src/app/features/cliente/cliente.module.ts` adicionando em imports `SharedModule`

### Alterando conteúdo do main
Agora vamos adicionar um link para a entidade cliente no main
alterando o arquivo `src/app/features/main/main.component.html`.

```
<p-panel styleClass="form-group" [toggleable]="true">
  <p-header>
    <span>Entidades</span>
  </p-header>
  <div class="ui-fluid">
    <div class="ui-g">
      <div class="ui-g-12" routerLink="../cliente" style="cursor: pointer;">Clientes</div>
    </div>
  </div>
</p-panel>

```

### Ajustando as rotas.
Vamos ajustar as rotas de cada implementação para podermos navegar no sistema.

* Rotas do main, alterar o arquivo `src/app/features/main/main.routing.module.ts` conforme abaixo:

```
import { NgModule } from "@angular/core";
import { RouterModule, Routes } from "@angular/router";
import { MainComponent } from "~features/main/main.component";

export const routes: Routes = [
    {
        path: "main",
        component: MainComponent,
        data: {
            routeTitle: `Página Inicial`,
        },
    },
    {
        path: "",
        redirectTo: "/main",
        pathMatch: "full",
    },
];

@NgModule({
    imports: [RouterModule.forChild(routes)],
    exports: [RouterModule]
})
export class MainRoutingModule {}

```


* Rotas do cliente, alterar o arquivo `src/app/features/cliente/cliente-routing.module.ts` conforme abaixo:

```
import { Component, NgModule } from "@angular/core";
import { RouterModule, Routes } from "@angular/router";
import { ListComponent } from "~features/cliente/views/list/list.component";
import { FormComponent } from "~features/cliente/views/form/form.component";


@Component({
  template: `<router-outlet></router-outlet>`,
})
export class EmptyComponent {
}

export const routes: Routes = [
  {
    path: "cliente",
    component: EmptyComponent,
    data: {
      routeTitle: `Clientes`,
    },
    children: [
      {
        path: "",
        component: ListComponent,
      },
      {
        path: ":cliente",
        component: EmptyComponent,
        data: {
          routeTitle: `Formulário`,
        },
        children: [
          {
            path: "",
            component: FormComponent,
          },
        ],
      },
    ],
  },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
  declarations: [EmptyComponent],
})
export class ClienteRoutingModule {
}

```

### Criando componentes de CRUDL
Agora para completar falta criar os components de formulário e listagem, abaixo vamos então cria-los:

```
ng g c /features/cliente/views/form --spec=false -m
ng g c /features/cliente/views/list --spec=false -m
```

### Editando os arquivos
Vamos então adicionar os conteúdos dos componentes seguindo os passos abaixo:

* Editando o `src/app/features/cliente/views/list/cliente-list.component.ts`;

```
import * as moment from 'moment';
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { FormBuilder, FormControl, FormGroup, Validators } from '@angular/forms';
import { LazyLoadEvent, SortMeta } from 'primeng/components/common/api';
import { ConfirmationService } from 'primeng/primeng';
import { MessageService } from 'primeng/components/common/messageservice';
import { forkJoin, Subject } from 'rxjs';
import { finalize, takeUntil } from 'rxjs/operators';
import { FieldType, FormField, IToken } from '@seniorsistemas/angular-components';

import { Cliente } from '~core/entities/cliente/cliente-dto';
import { ClienteService } from '~core/entities/cliente/cliente.service';

@Component({
  templateUrl: './list.component.html',
  providers: [ConfirmationService],
})
export class ListComponent implements OnInit, OnDestroy {
  public allPermissions: any = {};
  public permissions: any = {};
  public localeConfig: any = {};

  public clienteCurrentListParams: ListParams = { page: 0, size: 10, sort: [], filterData: {} };
  public clienteGridData: Cliente[];
  public clienteGridColumns: any[];
  public clienteGridLoading: boolean;
  public clienteTotalRecords: number;
  public clienteSelection: Cliente[];

  public clienteSearchFields: FormField[];
  public clienteFiltersForm: FormGroup;
  public clienteFiltersPanelCollapsed = true;
  public clienteSearchTokens: IToken[] = [];

  private ngUnsubscribe = new Subject();

  constructor(
    private router: Router,
    private route: ActivatedRoute,
    private clienteService: ClienteService,
    private confirmationService: ConfirmationService,
    private messageService: MessageService,
    private formBuilder: FormBuilder
  ) {
  }

  public ngOnInit() {

    const idTitle = 'Id';
    const nomeTitle = 'Nome';
    const dataNascimentoTitle = 'Data de nascimento';
    const creditoHabilitadoTitle = 'Creditado?';
    const cpfTitle = 'CPF';

    this.clienteGridLoading = true;
    this.clienteGridColumns = [
      { field: 'id', header: idTitle },
      { field: 'nome', header: nomeTitle },
      { field: 'dataNascimento', header: dataNascimentoTitle },
      { field: 'creditoHabilitado', header: creditoHabilitadoTitle },
      { field: 'cpf', header: cpfTitle },
    ];

    this.clienteSearchFields = [
      new FormField({
        name: 'id',
        label: idTitle,
        type: FieldType.String,
      }),
      new FormField({
        name: 'nome',
        label: nomeTitle,
        type: FieldType.String,
      }),
      new FormField({
        name: 'dataNascimento',
        label: dataNascimentoTitle,
        type: FieldType.Date,
      }),
      new FormField({
        name: 'creditoHabilitado',
        label: creditoHabilitadoTitle,
        type: FieldType.Boolean,
      }),
      new FormField({
        name: 'cpf',
        label: cpfTitle,
        type: FieldType.String,
      }),
    ];

    this.clienteFiltersForm = this.formBuilder.group({
      id: [undefined, Validators.compose([])],
      nome: [undefined, Validators.compose([])],
      dataNascimento: [undefined, Validators.compose([])],
      creditoHabilitado: [undefined, Validators.compose([])],
      cpf: [undefined, Validators.compose([])],
    });
  }

  public ngOnDestroy() {
    this.ngUnsubscribe.next();
    this.ngUnsubscribe.complete();
  }

  public clienteSearch(table: any) {
    if (!this.clienteFiltersForm.valid) {
      return this.validateAllFormFields(this.clienteFiltersForm);
    }

    const filterData = this.clienteFiltersForm.getRawValue();
    this.clienteFiltersPanelCollapsed = true;
    this.clienteResetGrid(table, { filterData });
  }

  public clienteClear(table: any) {
    this.clienteFiltersForm.reset();
    const filterData = this.clienteFiltersForm.getRawValue();
    this.clienteResetGrid(table, { filterData });
  }

  public clienteRemoveToken(table: any, token: IToken) {
    this.clienteFiltersForm.get(token.id).setValue(undefined);
    const filterData = this.clienteFiltersForm.getRawValue();
    this.clienteResetGrid(table, { filterData });
  }

  public clienteGridChange(event: LazyLoadEvent) {
    const size = event.rows;
    const page = event.first / size;
    const sort = event.multiSortMeta;

    return this.clienteUpdateGrid({ page, size, sort });
  }

  public clienteAddClick() {
    this.router.navigate(['new'], { relativeTo: this.route });
  }

  public clienteEditClick() {
    this.router.navigate([this.clienteSelection[0].id], { relativeTo: this.route });
  }

  public clienteDeleteClick(table: any) {
    this.confirmationService.confirm({
      message: 'Deseja realemnte deletar esse cliente?',
      header: 'Delete',
      accept: () => {
        forkJoin(this.clienteSelection.map(cliente => this.clienteService.delete(cliente.id)))
          .pipe(takeUntil(this.ngUnsubscribe))
          .subscribe(() => {
            this.messageService.add({
              severity: 'success',
              summary: 'Sucesso!',
              detail: 'Cliente deletado com sucesso.',
            });
            this.clienteResetGrid(table);
          });
      },
    });
  }

  private clienteUpdateGrid(listParams: ListParams = {}) {
    this.clienteCurrentListParams = { ...this.clienteCurrentListParams, ...listParams };
    const { page, size, sort, filterData } = this.clienteCurrentListParams;

    this.clienteSearchTokens = this.clienteSearchFields
      .filter(({ name }) => filterData[name] != undefined)
      .map(({ name, label, type }) => {
        const value = filterData[name];
        let labelValue = value;

        if (type == FieldType.Date) labelValue = moment(value).format('L');
        else if (type == FieldType.Time) labelValue = moment(value).format('LTS');
        else if (type == FieldType.DateTime) labelValue = moment(value).format('L LTS');

        return { id: name, label: `${label}: ${labelValue}` };
      });

    const filterQuery = this.clienteSearchFields
      .filter(({ name }) => filterData[name] != undefined)
      .map(({ name, type }) => {
        const value = filterData[name];

        if (typeof value == 'number') return `${name} eq ${value}`;
        else if (type == FieldType.Date) return `${name} eq '${moment(value).format('YYYY-MM-DD')}'`;
        else if (type == FieldType.Time) return `${name} eq '${moment(value).format('HH:mm:ss')}'`;
        else if (type == FieldType.DateTime) return `${name} eq '${moment(value).format()}'`;
        else if (type == FieldType.Enum) return `${name} eq ${value}`;
        else if (type == FieldType.String) return `containing(lower(${name}), lower('${value}'))`;
        else return `${name} eq '${value}'`;
      })
      .join(' and ');

    this.clienteGridLoading = true;
    const displayFields = this.clienteGridColumns.map(column => column.field);

    this.clienteService
      .list({ page, size, sort, filterQuery, displayFields })
      .pipe(
        takeUntil(this.ngUnsubscribe),
        finalize(() => {
          this.clienteGridLoading = false;
        })
      )
      .subscribe((list: any) => {
        this.clienteSelection = [];
        this.clienteGridData = list.contents;
        this.clienteTotalRecords = list.totalElements;
      });
  }

  private clienteResetGrid(table: any, listParams?: ListParams) {
    if (listParams) this.clienteCurrentListParams = { ...this.clienteCurrentListParams, ...listParams };
    this.clienteCurrentListParams = { ...this.clienteCurrentListParams, page: 0, sort: [] };
    table.reset();
  }

  private validateAllFormFields(formGroup: FormGroup) {
    Object.keys(formGroup.controls).forEach(field => {
      const control = formGroup.get(field);
      if (control instanceof FormControl) control.markAsDirty({ onlySelf: true });
      else if (control instanceof FormGroup) this.validateAllFormFields(control);
    });
  }
}

interface ListParams {
  page?: number;
  size?: number;
  sort?: SortMeta[];
  filterData?: any;
}

```

* Editando o `src/app/features/cliente/views/list/cliente-list.component.html`;

```
<p-confirmDialog [acceptLabel]="'Sim'" acceptIcon="" [rejectLabel]="'Não'" rejectIcon=""></p-confirmDialog>
<p-panel styleClass="form-group" [toggleable]="true" [(collapsed)]="clienteFiltersPanelCollapsed">
  <p-header>
    Filtros
    <s-token-list [tokens]="clienteSearchTokens" (tokenRemoved)="clienteRemoveToken(clienteTable, $event)"
                  [removableTokens]="true"></s-token-list>
  </p-header>
  <form [formGroup]="clienteFiltersForm" autocomplete="off">
    <s-dynamic-form [fields]="clienteSearchFields" [form]="clienteFiltersForm" [errorMessages]="{pattern: 'Inválido'}"></s-dynamic-form>
    <div class="ui-g">
      <div class="ui-g-12">
        <button id="filter-button" class="ui-button" type="submit" pButton [label]="'Filtrar'" (click)="clienteSearch(clienteTable)"></button>
        <button id="clear-button" class="ui-button ui-button-link" type="button" pButton [label]="'Limpar'"
                (click)="clienteClear(clienteTable)"></button>
      </div>
    </div>
  </form>
</p-panel>
<p-panel>
  <p-header>
    Listagem de clientes
  </p-header>
  <s-empty-state id="cliente-empty-state" *ngIf="clienteGridData && !clienteGridData.length" [title]="'Nenhum cliente encontrado'"
                 [showPrimaryAction]="permissions.incluir" [primaryActionLabel]="'Adicionar'" (primaryAction)="clienteAddClick()"
                 [description]="'Não existem clientes cadastrados na sua base de dados'"></s-empty-state>
  <div [attr.data-hidden]="!clienteGridData?.length">
    <div class="ui-g">
      <div class="ui-g-12">
        <button id="clienteAdd" type="button" pButton [label]="'Adicionar'" *ngIf="permissions.incluir"
                (click)="clienteAddClick()"></button>
        <button id="clienteEdit" type="button" class="ui-button-secondary" pButton [label]="'Editar'"
                [disabled]="!clienteSelection || clienteSelection.length !== 1" (click)="clienteEditClick()"></button>
        <button id="clienteDelete" type="button" class="ui-button-secondary" pButton [label]="'Deletar'"
                (click)="clienteDeleteClick(clienteTable)" [disabled]="!clienteSelection || !clienteSelection.length"
                *ngIf="permissions.excluir"></button>
      </div>
    </div>
    <div class="ui-g">
      <div class="ui-g-12">
        <p-table #clienteTable [value]="clienteGridData" [columns]="clienteGridColumns" dataKey="id" [lazy]="true"
                 [scrollable]="true" [resizableColumns]="true" sortMode="multiple" [paginator]="true"
                 [totalRecords]="clienteTotalRecords" rows="10" [rowsPerPageOptions]="[10, 20, 50, 100]"
                 [(selection)]="clienteSelection" (onLazyLoad)="clienteGridChange($event)" [loading]="clienteGridLoading">
          <ng-template pTemplate="colgroup" let-columns>
            <colgroup>
              <col *ngFor="let col of columns" [style.width]="col.width">
            </colgroup>
          </ng-template>
          <ng-template pTemplate="header" let-columns>
            <tr>
              <th style="width: 37px">
                <p-tableHeaderCheckbox></p-tableHeaderCheckbox>
              </th>
              <th *ngFor="let col of columns" [pSortableColumn]="col.field" pResizableColumn>
                <div class="senior-header">
                  <span class="senior-header-title">{{col.header}}</span>
                  <p-sortIcon [field]="col.field"></p-sortIcon>
                </div>
              </th>
            </tr>
          </ng-template>
          <ng-template pTemplate="body" let-rowData let-columns>
            <tr [pSelectableRow]="rowData">
              <td style="width: 37px">
                <p-tableCheckbox [value]="rowData"></p-tableCheckbox>
              </td>
              <td (click)="clienteSelection = [rowData]">
                <span>{{rowData["id"]}}</span>
              </td>
              <td (click)="clienteSelection = [rowData]">
                <span>{{rowData["nome"]}}</span>
              </td>
              <td (click)="clienteSelection = [rowData]">
                <span>{{rowData["dataNascimento"]}}</span>
              </td>
              <td (click)="clienteSelection = [rowData]">
                <p-checkbox [(ngModel)]="rowData['creditoHabilitado']" [disabled]="true" [binary]="true"></p-checkbox>
              </td>
              <td (click)="clienteSelection = [rowData]">
                <span>{{rowData["cpf"]}}</span>
              </td>
            </tr>
          </ng-template>
          <ng-template pTemplate="paginatorright">
            <span>Total de itens {{clienteTotalRecords}}</span>
          </ng-template>
        </p-table>
      </div>
    </div>
  </div>
</p-panel>

```

* Editando o `src/app/features/cliente/views/form/cliente-form.component.ts`;

```
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { MessageService } from 'primeng/components/common/messageservice';
import { ConfirmationService } from 'primeng/api';
import { FormBuilder, FormControl, FormGroup, Validators } from '@angular/forms';
import { Subject } from 'rxjs';
import { takeUntil, tap } from 'rxjs/operators';

import { Cliente } from '~core/entities/cliente/cliente-dto';

import { ClienteService } from '~core/entities/cliente/cliente.service';

@Component({
  templateUrl: './form.component.html',
  providers: [ConfirmationService],
})
export class FormComponent implements OnInit, OnDestroy {
  public localeConfig: any = {};
  public permissions: any = {};
  public allPermissions: any = {};

  public formGroup: FormGroup;
  public loading: boolean;

  public mainPanelCollapsed = false;

  private ngUnsubscribe = new Subject();
  private routeParams: any;

  constructor(
    private clienteService: ClienteService,
    private router: Router,
    private route: ActivatedRoute,
    private messageService: MessageService,
    private confirmationService: ConfirmationService,
    private formBuilder: FormBuilder,
  ) {
  }

  public ngOnInit() {
    this.createForm();
    this.route.params.pipe(takeUntil(this.ngUnsubscribe)).subscribe((params: any) => {
      this.routeParams = params;

      if (!this.isNew()) {
        this.loading = true;
        this.clienteService
          .get(this.routeParams.cliente)
          .pipe(takeUntil(this.ngUnsubscribe))
          .subscribe((cliente: any) => {
            const canEdit = this.isNew() || this.permissions.editar;
            if (!canEdit) this.formGroup.disable();

            this.formGroup.patchValue(Cliente.fromDto(cliente));
            this.loading = false;
          });
      } else {
        this.formGroup.patchValue(new Cliente());
      }
    });

  }

  public ngOnDestroy() {
    this.ngUnsubscribe.next();
    this.ngUnsubscribe.complete();
  }

  public isNew() {
    return this.routeParams.cliente == 'new';
  }

  public cancel() {
    this.goBack();
  }

  public save() {
    if (!this.formGroup.valid) return this.validateAllFormFields(this.formGroup);
    this.getSaveObservable()
      .pipe(takeUntil(this.ngUnsubscribe))
      .subscribe(() => {
        this.messageService.add({
          severity: 'success',
          summary: 'Sucesso',
          detail: 'Cliente salvo com sucesso',
        });
        this.goBack();
      });
  }

  public delete() {
    this.confirmationService.confirm({
      message: 'Por favor confirme',
      header: 'Deseja realmente deletar esse cliente?',
      accept: () =>
        this.getDeleteObservable()
          .pipe(takeUntil(this.ngUnsubscribe))
          .subscribe(),
    });
  }

  private createForm() {
    this.formGroup = this.formBuilder.group({
      id: [{ value: undefined, disabled: true }, Validators.compose([])],
      nome: [{ value: undefined, disabled: false }, Validators.compose([Validators.required])],
      dataNascimento: [{ value: undefined, disabled: false }, Validators.compose([Validators.required])],
      creditoHabilitado: [{ value: undefined, disabled: false }, Validators.compose([])],
      cpf: [{ value: undefined, disabled: false }, Validators.compose([Validators.required])],
      custom: [],
    });
  }

  private goBack() {
    const previousRoute = '../';
    this.router.navigate([previousRoute], { relativeTo: this.route.parent });
  }

  private validateAllFormFields(formGroup: FormGroup) {
    Object.keys(formGroup.controls).forEach(field => {
      const control = formGroup.get(field);
      if (control instanceof FormControl) control.markAsDirty({ onlySelf: true });
      else if (control instanceof FormGroup) this.validateAllFormFields(control);
    });
  }

  private getSaveObservable() {
    const { value } = this.formGroup;
    const clienteDto = Cliente.toDto(value);

    let observable;

    if (this.isNew()) {
      observable = this.clienteService.insert(clienteDto);
    } else {
      const id = this.routeParams.cliente;
      observable = this.clienteService.update(id, clienteDto);
    }

    return observable;
  }

  private getDeleteObservable() {
    return this.clienteService.delete(this.routeParams.cliente).pipe(
      tap(() => {
        this.messageService.add({
          severity: 'success',
          summary: 'Sucesso',
          detail: 'Cliente deletado com sucesso',
        });
        this.goBack();
      })
    );
  }
}

```

* Editando o `src/app/features/cliente/views/form/cliente-form.component.html`;

```HTML
<p-confirmDialog acceptLabel="{{'Sim'}}" acceptIcon="" rejectLabel="{{'Não'}}"
                 rejectIcon="">
</p-confirmDialog>
<form [formGroup]="formGroup" novalidate>
  <p-panel styleClass="form-group" [toggleable]="false" [collapsed]="mainPanelCollapsed">
    <p-header>
      Formulário de cadastro de clientes
    </p-header>
    <div class="ui-fluid">
      <div class="ui-g">
        <div class="ui-g-12 ui-md-6 required">
          <label for="nome">Nome</label>
          <input type="text" id="nome" name="nome" pInputText formControlName="nome" autocomplete="off" />
          <s-control-errors [control]="formGroup.controls['nome']" [errorMessages]="{ required: 'Campo Obrigatório' }"></s-control-errors>
        </div>
        <div class="ui-g-12 ui-md-6 required">
          <label>Data de nascimento</label>
          <p-calendar inputId="dataNascimento" name="dataNascimento" [showIcon]="true" formControlName="dataNascimento"
                       ></p-calendar>
          <s-control-errors [control]="formGroup.controls['dataNascimento']" [errorMessages]="{ required: 'Campo Obrigatório' }"></s-control-errors>
        </div>
        <div class="ui-g-12 ui-md-6">
          <label>Creditado?</label>
          <div class="ui-inputgroup">
            <p-checkbox inputId="creditoHabilitado" name="creditoHabilitado" binary="true" formControlName="creditoHabilitado"></p-checkbox>
          </div>
        </div>
        <div class="ui-g-12 ui-md-6 required">
          <label for="cpf">Cpf</label>
          <input type="text" id="cpf" name="cpf" pInputText formControlName="cpf" autocomplete="off" />
          <s-control-errors [control]="formGroup.controls['cpf']" [errorMessages]="{ required: 'Campo Obrigatório' }"></s-control-errors>
        </div>
      </div>
    </div>
    <p-footer>
      <button id="save" type="submit" pButton label="Salvar" (click)="save()" *ngIf="isNew() || permissions.editar"></button>
      <button id="delete" type="button" class="ui-button-secondary" pButton label="Deletar"
              (click)="delete()" *ngIf="!isNew() && permissions.excluir && !loading"></button>
      <button id="cancel" type="button" class="ui-button-link" pButton label="{{'Cancelar'}}" (click)="cancel()"></button>
    </p-footer>
  </p-panel>
</form>

```

### Finalizando
Agora temos no CRUDL pronto e podemos testar o funcionamento.
