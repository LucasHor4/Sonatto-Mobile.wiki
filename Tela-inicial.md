# Estrutura: 
### A tela inicial conta principalmente com um FutureBuilder que puxa os dados dos produtos de um FutureList para exibir os produtos.
<img width="1106" height="207" alt="image" src="https://github.com/user-attachments/assets/60235abf-99cd-4532-be91-0fae884111a8" />

<img width="1106" height="310" alt="image" src="https://github.com/user-attachments/assets/52e080cd-8f69-4f33-b7c1-751137a9dfa7" />


### Com os dados da lista carregados, é feita uma classificação e tratamento de quais produtos da lista vão ser exibidos e em que ordem.

<img width="1106" height="621" alt="image" src="https://github.com/user-attachments/assets/2556441b-c5e5-41e4-a29d-1a6f65880ad3" />

### Após isso é mostrado dentro de uma lista por meio de Silvers os itens da tela, no caso os Silvers são blocos de renderização que altamente customizáveis. Alguns deles levam algum tempo para carregar, tempo de menos de 1 segundo ou mais que varia devido as imagens serem da internet e também considerando o tempo de construção dos produtos.

<img width="1106" height="693" alt="image" src="https://github.com/user-attachments/assets/8f3cb4ff-eb20-4c4c-94b0-26f1a5edab40" />


### Aqui por exemplo é usado um item Silver, no caso um SliverToBoxAdapter (que permite que widgets sejam criados dentro do CustomScrollView, que é um widget que permite criar listas "escrolaveis" customizadas), que é responsável por exibir certos produtos sejam eles filtrados por nome ou categoria (acionados por entradas de texto e botões também mostrados abaixo).

<img width="1106" height="418" alt="image" src="https://github.com/user-attachments/assets/dd4f1849-029e-41bc-8936-2f6d2bc4da43" />
<img width="1106" height="795" alt="image" src="https://github.com/user-attachments/assets/0e5d982a-bac6-4e93-8dff-b6356064bdd1" />

Botões que permitem a alteração
<img width="1106" height="699" alt="image" src="https://github.com/user-attachments/assets/f9163b4a-3599-4162-8ec2-449aa6c1b631" />
<img width="1106" height="361" alt="image" src="https://github.com/user-attachments/assets/70e922ff-5dd3-4bfa-881d-37e36c305d4a" />

### Os demais itens da tela são exibidos nessa mesma forma, todos contendo um meio de variar a exibição conforme o Visibility.

### Para exibir os itens na parte de baixo da tela (os de pesquisa e de voltar para casa) foi usado o persistentFooterButtons, que quando clicados mostram as categorias(botões que ao clicar mostram os produtos da respectiva categoria) ou o TextField(que vai exibir os produtos conforme o nome).

***









