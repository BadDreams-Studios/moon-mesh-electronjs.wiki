# Moon Servidor Distribuído
O Moon será para os aplicativos como se fosse um servidor centralizado, onde cada aplicativo deve enviar requisições para o servidor e estas por sua vez terão as regras validadas. Conforme o servidor receba essas requisições irá passar por um processo de validação, enviando ao aplicativo e obtendo um retorno, que quando concluído irá efetivar a transação enviando ao aplicativo a confirmação e persistindo no banco de dados.

**Considere as nomenclaturas:**
1) Nó: Cada Instalação do Moon Mesh
2) Aplicativo: Programa usado pelo usuário final (ou serviço que se comunica com o Nó)
3) Rollback: Retorno de script do banco de dados da versão atual para versão anterior
4) CRDT: [Conflict-free replicated data type](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type), ou seja, forma de representar alterações em dados de forma que sejam mescláveis ou incrementais, em redes distribuídas e sem a necessidade de resolução de conflitos, com algumas poucas exceções.

## Autenticação do aplicativo ao Moon Mesh
A integração com o Moon ocorre utilizando o protocolo websocket, durante o processo de estabelecimento de conexão alguns dados são trocados entre o Moon e o aplicativo. O aplicativo deve enviar ao Moon uma chave publica no momento da conexão, o Moon irá criptografar um numero aleatório usando a chave publica recebida e enviará ao aplicativo, o aplicativo deve descriptografar a mensagem e responder ao Moon com o valor descriptografado, o Moon irá verificar se a resposta recebida é a mesma que o valor aleatório gerado antes de enviar a mensagem, com isso o Moon garante que quem emitiu a mensagem é dono da chave privada relacionada a chave publica e com isso pode-o tratar como dono.

## Inicialização de um aplicativo
Após a autenticação ter sido concluída, o Moon começara um processo de descoberta entre os nós para tentar identificar outros nós que já possuem dados referente ao aplicativo, esse processo pode levar algum tempo e pode aumentar conforme a rede cresça.
Passando um determinado tempo (calculado e estabelecido pelo nó), não encontrando nenhum outro nó com dados do aplicativo, irá solicitar ao aplicativo a versão, enviando a maior versão encontrada para o aplicativo(que pode ser nenhuma, uma mensagem em branco). Após o envio da versão o Moon aguarda a resposta do aplicativo para saber se deve prosseguir ou aguardar o processo de atualização.

## Processo de verificação/sincronização
O Moon considera que existem 3 versões do aplicativo: Uma que é do aplicativo que esta se comunicando, uma que é do ultimo uso do aplicativo e uma que é recebida de outros nós. Após estabelecer a autenticidade do aplicativo o Moon iniciará um processo para verificação de dados do aplicativo, que podem ocorrer algumas situações:
1. Não existem dados locais e não foram encontrados dados remotos
   * Moon  encaminha ao aplicativo uma mensagem de atualização sem a versão, identificando assim que deve prosseguir enviando os scripts desde o inicio.

2. Existem dados locais e não foram encontrados dados remotos
   * Moon encaminha ao aplicativo uma mensagem de atualização com a versão encontrada. O aplicativo inicia o envio dos scripts a partir da versão informada até a versão do aplicativo.

3. Não existem dados locais e foram encontrados dados remotos
   * Moon encaminha ao aplicativo uma mensagem de atualização com a versão encontrada. O aplicativo inicia o envio dos scripts a partir da versão informada até a versão do aplicativo.

4. Existem dados locais e foram encontrados dados remotos 
   * Moon encaminha ao aplicativo uma mensagem de atualização com a versão encontrada. O aplicativo inicia o envio dos scripts a partir da versão informada até a versão do aplicativo.

O Moon entende que não existem rollbacks de versão dos aplicativos, caso uma versão seja defeituosa e precise retomar, pode ser controlado adicionando uma nova clausula a versão, por exemplo: 1.00v foi lançada, foi identificado um problema grave, a 1.00v-R0.009 é lançada. Dessa forma é possivel identificar o aplicativo localizar o script de rollback da versão 1.00 para 0.09 mas mantendo a imutabilidade do Moon. Quem define se deve atualizar ou não é o aplicativo, nesse processo o Moon apenas envia a versão e aguarda a resposta do aplicativo, caso seja positiva vai liberar o aplicativo para se comunicar e passará a enviar os dados, caso contrario vai aguardar até que o aplicativo envie os scripts e informe que finalizou.

## Conexão estabilizada
Tendo atualizado os dados e também a versão do aplicativo, o mesmo passará a estar apto para registrar dados no Moon ou para receber informação de outros aplicativos clientes da mesma chave publica que também estão usando o Moon.

## Transmissão de informação e consolidação
O Moon vai utilizar basicamente o conceito de CRDTs para trocar informação entre os nós e agregar essas informações resolvendo eventuais conflitos. Algumas diretivas devem ser consideradas, segue abaixo:

1. Exceto em atualização de versão é que as operações de alteração de estrutura do banco de dados podem ser realizadas.
2. O aplicativo pode enviar ações aninhadas (ação dentro de ação), onde o Moon vai avaliar se as ações inferiores (ultimas da lista) são bem sucedidas e repetir o processo para as transações superiores até chegar a raiz. Caso qualquer uma delas não seja bem sucedia toda hierarquia é descartada.
2. O Moon vai solicitar para própria aplicação executar as ações, pois a Moon não armazena nenhuma regra de negocio da aplicação, apenas o armazenamento de dados confirmados e também irá transmitir a ação para outros nós executarem.
3. A ação ação executada não implica que ela é valida, a mesma somente é considerada valida determinada regra do nó [a ser determinado como será]. Haverá formas de cada aplicativo colaborar com a priorização da regra.


