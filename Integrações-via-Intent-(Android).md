1. Intent
Através do recurso de Intents do Android o Tabmedia pode ser aberto de várias maneiras, executando funcionalidades diversas. A base é a mesma para todas as chamadas, o que muda são os extras que você irá enviar.

Base:
	Intent intent = new Intent();
	intent.addFlags(Intent.FLAG_INCLUDE_STOPPED_PACKAGES);
	intent.setAction("br.com.tabmedia.openTabmedia");
	– extras –
	sendBroadcast(intent);

Apresentações

Iniciar uma apresentação no modo grade

Exemplo:  
	intent.putExtra("specialityName", “CLG”);

	* a especialidade deve ser passada no extra specialityName

Iniciar uma apresentação no modo grade fornecendo os dados de um doutor (mais utilizada pelos sistemas de visitação) 

	intent.putExtra("specialityName", “CLG”);
	intent.putExtra("crm", str);
	intent.putExtra("crmUF", str);
	intent.putExtra("name", str);

A especialidade deve ser passada no extra specialityName 
Crm deve ser passado no extra crm 
Crm uf deve ser passado no extra crmUF
O nome do doutor deve ser passado no extra name 

Iniciar uma apresentação a partir dos códigos dos produtos (mais utilizada pelos sistemas de visitação)
Exemplo: 
	Intent.putExtra("products", “12;1;567;34”);

Os códigos dos produtos devem ser passados no extra products separados por “;” 
Assim como o exemplo acima é possível utilizar os parâmetros crm, crmUf e name para inserir os dados do doutor 

Abrir uma apresentação a partir do ID, funciona somente se o modo catalogo estiver habilitado
intent.putExtra("presentationId", “123”);
	
O ID da apresentação deve ser passado no extra  presentationId
Caso seja necessário você poderá utilizar a função de recuperar o JSON dos dados para abrir o VA com os dados do doutor atual, se houver algum. Para isso verifique o item correspondente na sessão de Integração HTML 

Catalogo de produtos 
Exemplo: 
	intent.putExtra(“page”, “presentationsCatalog”);


Selecionar o produto X e abrir menu de VA,

Exemplo: 
	intent.putExtra(“page”, “presentationsCatalog”);
	intent.putExtra(“menu”, “va”);
	intent.putExtra(“productId”, “123”);

* o ID do produto deve ser passado no extra productId

Selecionar o produto X e abrir menu de lâminas

Exemplo: 
	intent.putExtra(“page”, “presentationsCatalog”);
	intent.putExtra(“menu”, “leaf”);
	intent.putExtra(“productId”, “123”);

* o ID do produto deve ser passado no extra productId

Selecionar o produto X e abrir menu de arquivos

Exemplo: 
	intent.putExtra(“page”, “presentationsCatalog”);
	intent.putExtra(“menu”, “file”);
	intent.putExtra(“productId”, “123”);

* o ID do produto deve ser passado no extra productId

Abrir menu de apresentações customizadas
Exemplo: 
intent.putExtra(“page”, “presentationsCustom”);
Treinamentos

Abrir módulo de treinamento
Exemplo: 
	intent.putExtra(“page”,“trainingCatalog”);

Selecionar o produto X e abrir menu de conteúdos

Exemplo: 
	intent.putExtra(“page”,“trainingCatalog”);
	intent.putExtra(“menu”, “content”);
	intent.putExtra(“productId”, “123”);
* o ID do produto deve ser passado no extra productId

Selecionar o produto X e abrir menu de arquivos

Exemplo: 
	intent.putExtra(“page”,“trainingCatalog”);
	intent.putExtra(“menu”, “file”);
	intent.putExtra(“productId”, “123”);
* o ID do produto deve ser passado no extra productId
Abrir um treinamento a partir do ID 

Exemplo: 
	intent.putExtra(“presentationId”,“123”);
* o ID do treinamento deve ser passado no extra presentationId


Avaliações / Pesquisas

Abrir uma avaliação / pesquisa a partir do ID

Exemplo: 
	intent.putExtra(“evaluationId”,“123”);
* o ID da avaliação/pesquisa deve ser passado no extra evaluationId
