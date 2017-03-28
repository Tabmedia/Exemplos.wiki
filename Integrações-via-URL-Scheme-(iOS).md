Através do recurso URL Scheme do iOS o Tabmedia pode ser aberto de várias maneiras, executando funcionalidades diversas.
<br/>

# Apresentações

<br/>

## Iniciar uma apresentação no modo grade

* A especialidade deve ser passada no parâmetro speciality

`tabmedia://?speciality=CLG`
<br/>
<br/>

## Iniciar uma apresentação no modo grade fornecendo os dados de um doutor (mais utilizada pelos sistemas de visitação)

* A especialidade deve ser passada no parâmetro speciality
* O crm deve ser passado no parâmetro crm
* O crm uf deve ser passado no parâmetro crmUf
* O nome do doutor deve ser passado no parâmetro name

`tabmedia://?speciality=CLG&crm=123456&crmUf=SP&name=nome%20do%20doutor`
<br/>
<br/>

## Iniciar uma apresentação no modo grade fornecendo os dados de mais de um doutor

* As regras dos parâmetros são iguais a chamada anterior
* “;” deve ser utilizado em todos os parâmetros para separar os dados
dos doutores
* Os parametros crm, crmUf e name devem ter a mesma quantidade de
variáveis separadas por “;”, caso contrário a chamada será invalidada

`tabmedia://?speciality=CLG&crm=1234;9876&crmUf=SP;RJ&name=nome%20do%20doutor;nome%20do%20%20outro%20doutor`
<br/>
<br/>

## Iniciar uma apresentação a partir dos códigos dos produtos (mais utilizada pelos sistemas de visitação)

* Os códigos dos produtos devem ser passados no parâmetro products
separados por “;”
* Assim como o exemplo acima é possível utilizar os parâmetros crm,
crmUf e name para inserir os dados do doutor

`tabmedia://?products=1;2;3;4;5;6;7`
<br/>
<br/>

## Abrir uma apresentação a partir do id

* Funciona somente se o modo catálogo estiver habilitado
* O id da apresentação deve ser passado no parâmetro presentation-id

`tabmedia://?presentation-id=47536`
<br/>
<br/>

# Catálogo de produtos

<br/>

## Abrir o catálogo

`tabmedia://?page=presentations-main&menu=catalog`

<br/>
<br/>

## Selecionar um produto e abrir na categoria VA

* O id do produto deve ser passado no parâmetro product-id

`tabmedia://?page=presentations-catalog&product-id=2&menu=va`
<br/>
<br/>

<br/>
<br/>

## Selecionar um produto e abrir na categoria Conteúdos

* O id do produto deve ser passado no parâmetro product-id

`tabmedia://?page=presentations-catalog&product-id=2&menu=content`
<br/>
<br/>

# Treinamentos

<br/>

## Abrir módulo de treinamentos

`tabmedia://?page=trainings-main&menu=catalog`

<br/>
<br/>

## Selecionar um produto

* O id do produto deve ser passado no parâmetro product-id


`tabmedia://?page=trainings-catalog&product-id=2&menu=content`
<br/>
<br/>

## Abrir um treinamento a partir do id

* O id do treinamento deve ser passado no parâmetro presentation-id

`tabmedia://?presentation-id=47536`
<br/>
<br/>

# Avaliações / Pesquisas

<br/>

## Abrir uma avaliação ou pesquisa a partir do id
* O id da avaliação / pesquisa deve ser passado no parâmetro evaluation-id
* Só funciona a partir de uma apresentação

`tabmedia://?evaluation-id=3247`
<br/>