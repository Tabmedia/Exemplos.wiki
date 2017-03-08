Através do recurso de Intents do Android o Tabmedia pode ser aberto de várias maneiras, executando funcionalidades diversas. A base é a mesma para todas as chamadas, o que muda são os extras que você irá enviar.

Base:
```java
    Intent intent = new Intent();
	intent.addFlags(Intent.FLAG_INCLUDE_STOPPED_PACKAGES);
	intent.setAction("br.com.tabmedia.openTabmedia");
	/*extras*/
	sendBroadcast(intent);
```

#Apresentações

##Iniciar uma apresentação no modo grade

```java
	intent.putExtra("specialityName", “Especialidade”);
```


##Iniciar uma apresentação no modo grade fornecendo os dados de um doutor (mais utilizada pelos sistemas de visitação) 
* A especialidade deve ser passada no extra specialityName 
* Crm deve ser passado no extra crm 
* Crm uf deve ser passado no extra crmUF
* O nome do doutor deve ser passado no extra name 

```java
	intent.putExtra("specialityName", “CLG”);
	intent.putExtra("crm", "12345");
	intent.putExtra("crmUF", "SP");
	intent.putExtra("name", "João");
```

##Iniciar uma apresentação a partir dos códigos dos produtos (mais utilizada pelos sistemas de visitação)
* Os códigos dos produtos devem ser passados no extra products separados por “;” 

```java
	Intent.putExtra("products", “12;1;567;34”);
```


##Abrir uma apresentação a partir do id 
* Funciona somente se o modo catálogo estiver habilitado
* O id da apresentação deve ser passado no extra  presentationId

```java
    intent.putExtra("presentationId", "123");
```	
 

#Catálogo de produtos 

```java
    intent.putExtra("page", "presentationsCatalog");
```

##Selecionar um produto com um menu selecionado (VA, Lâminas ou Arquivos)

* O id do produto deve ser passado no extra productId
* O filtro deverá ser passado no extra menu: VA = "va", Lâminas = "leaf", Arquivos = "file"



```java
	intent.putExtra("page", "presentationsCatalog");
	intent.putExtra("menu", "va");
	intent.putExtra("productId", "123");
```

##Abrir menu de apresentações customizadas

```java
intent.putExtra("page", "presentationsCustom");
```

#Treinamentos

##Abrir módulo de treinamento

```java
	intent.putExtra("page","trainingCatalog");
```

##Selecionar um produto com um menu selecionado (Conteúdos ou Arquivos)
* o id do produto deve ser passado no extra productId
* Conteúdos = content
* Arquivos = file

```java
	intent.putExtra("page","trainingCatalog");
	intent.putExtra("menu", "content");
	intent.putExtra("productId", "123");
```

##Abrir um treinamento a partir do id
* O id do treinamento deve ser passado no extra presentationId

```java 
	intent.putExtra("presentationId","123");
```


#Avaliações / Pesquisas

##Abrir uma avaliação ou pesquisa a partir do id
* o ID da avaliação/pesquisa deve ser passado no extra evaluationId

```java 
	intent.putExtra("evaluationId","123");
```

