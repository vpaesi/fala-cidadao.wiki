_CT realizado em 16/04/2025 às 17h30_

## **1. Cenário geral da aplicação “Fala Cidadão**
A aplicação “Fala Cidadão” é um site onde os cidadãos podem denunciar problemas urbanos. Para realizar uma denúncia, é necessário que o usuário esteja logado na plataforma, o que implica que ele já tenha se cadastrado previamente.
Se o usuário tentar acessar a página de inserção de denúncia sem estar logado, o sistema deverá exibir uma mensagem informando que o login é necessário e, automaticamente, redirecionar o usuário para a página de login.
Da mesma forma, se houver uma tentativa de login sem que o usuário possua cadastro, o sistema deverá exibir uma mensagem informando que o cadastro é necessário e, automaticamente, redirecionar o usuário para a página de cadastro.

### **1.1 Arquitetura**
O framework utilizado para a implementação do front-end do Fala Cidadão é o React, que possui uma arquitetura orientada a componentes.
Os dados são armazenados, por ora, em localhost.

## **2. Estratégia de Teste**
De acordo com o cenário e escopo definidos, serão conduzidos testes funcionais com o objetivo de validar se as funcionalidades da aplicação “Fala Cidadão” estão operando conforme o esperado, de acordo com os requisitos especificados.
As atividades de teste envolverão a verificação do fluxo de autenticação (login e cadastro), além do controle de acesso à funcionalidade de denúncia. Os testes irão avaliar, por exemplo, se o sistema bloqueia corretamente o acesso à página de denúncia para usuários não autenticados e se redireciona de forma adequada para as páginas de login ou cadastro, conforme o caso.
A técnica de teste funcional caixa-preta será utilizada, focando na entrada e saída das funcionalidades, sem considerar a estrutura interna do código. Os critérios de aceitação serão baseados no comportamento esperado descrito nos requisitos da aplicação.
Se necessário, extensões de inspeção, como o DevTools do Google Chrome, poderão ser utilizadas para auxiliar na verificação do comportamento da aplicação durante os testes manuais.

## **3. Classificação de Bugs**
Os Bugs serão classificados com as seguintes severidades:

* Blocker - Bug que bloqueia o teste de uma função ou feature causa crash na  aplicação / Botão não funciona impedindo o uso completo da funcionalidade / Bloqueia a entrega
* Grave - Funcionalidade não funciona como o esperado / Input incomum causa efeitos irreversíveis
* Moderada - Funcionalidade não atinge certos critérios de aceitação, mas sua funcionalidade em geral não é afetada / Mensagem de erro ou sucesso não é exibida
* Pequena - Quase nenhum impacto na funcionalidade porém atrapalha a experiência / Erro ortográfico / Pequenos erros de UI


## **4. DOD (Definition of Done - Definição de Pronto**
Será considerada pronta as funcionalidades que passarem pelas verificações e testes descritas nos cenários de testes, não apresentarem bugs com a severidade acima de Pequena, e passarem por uma validação de negócio de responsabilidade do time de produto.

## **5. Projeto de Casos de Teste**
![image](https://github.com/user-attachments/assets/5f9d869e-b114-4845-a662-33e3bb334ba8)

## 6. Execução
![image](https://github.com/user-attachments/assets/04708f5d-bf94-412e-ab82-99cc740fe85b)
![image](https://github.com/user-attachments/assets/36a671f5-cec7-4138-80da-4895825d6e8c)
![image](https://github.com/user-attachments/assets/56d9b04e-97ab-4a65-b79e-639860397345)

Foi encontrado um bug pequeno no CT05. Após o usuário realizar o Login, o sistema deveria redirecionar para a página inicial, contudo, esta redirecionando para a página de Lista de Denúncias. O Bug causa quase nenhum impacto na funcionalidade porém atrapalha a experiência. Considerando que este bug ainda não foi para o ambiente de produção, deve se dar atenção a ele antes da nova release, tendo esse bug uma baixa prioridade na sprint.

_Edit: Em 19/04/2025 foi corrigido o bug do CT05:_
![image](https://github.com/user-attachments/assets/0137e0fc-8f6c-4a05-964c-7bd2da0f32b4)

<p align="left">
  <img src="https://github.com/user-attachments/assets/d208925e-3ad0-49f5-b49e-4711f5295fc4" width="400"/>
  <img src="https://github.com/user-attachments/assets/586a964d-f2ba-4fa5-9b13-2976ba8731a8" width="400"/>
</p>

## **7. Análise dos Resultados e próximos passos**
Com base nos testes funcionais realizados, foi possível validar que os principais fluxos de autenticação e controle de acesso da aplicação “Fala Cidadão” estão funcionando corretamente. O sistema se comporta de maneira adequada ao redirecionar usuários não autenticados para as páginas de login ou cadastro, conforme o caso, e permite o acesso à funcionalidade de denúncia apenas para usuários logados.
Apesar disso, é importante destacar que os testes realizados cobrem apenas os fluxos básicos da aplicação. Com mais tempo disponível, seria recomendável:
Ampliar a cobertura de testes, incluindo cenários negativos (como campos em branco, senhas muito curtas, e-mails com formato inválido, etc.);

* Aplicar técnicas como partição de equivalência e análise do valor limite, especialmente em campos de entrada de dados (como o campo de data de nascimento);
* Utilizar ferramentas de automação de testes, como Cypress ou Selenium, para garantir repetibilidade e eficiência na execução dos testes;
* Realizar testes de usabilidade, para entender se o fluxo está claro e acessível para diferentes perfis de usuários;
* Incluir testes de compatibilidade em diferentes navegadores e dispositivos, garantindo que o sistema funcione bem em todos os contextos de uso.

De forma geral, os resultados indicam que a aplicação está estável nos fluxos principais, mas outros tipos de teste seriam necessários para garantir uma cobertura mais ampla e robusta.










