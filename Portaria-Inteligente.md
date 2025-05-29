# 1	Objetivo

O objetivo principal do projeto é reduzir o impacto causado pela adaptação de novos colaboradores na portaria, garantindo que a eficiência, segurança e agilidade desse setor sejam mantidas. Além disso, busca-se otimizar o processo de adaptação, tornando-o mais rápido e eficaz.

## 1.1	Necessidade de Negócio

Nas portarias, o processo de contratação muitas vezes se torna ineficiente devido ao extenso período de adaptação e treinamento dos novos colaboradores. Com o nosso software, buscamos acelerar essa integração, garantindo maior eficiência e eficácia na adaptação.

***(Garantimos que um problema é adaptação, já que um dos integrantes conhece uma pessoa que trabalhou na área)***

## 1.2	Visão atual do Negócio

![DiagramaAtividade_entrega](https://github.com/user-attachments/assets/7dec7949-8efa-45c2-ad58-6ed54f59743c)

![DiagramaAtividade_morador](https://github.com/user-attachments/assets/9229f93b-e5ee-4a9c-9e94-bb2e3ef365be)

![DiagramaAtividade_visitante](https://github.com/user-attachments/assets/b8c3cfd5-5798-4cfb-beb5-7a1da9ded533)

# 2	Contexto de Negócio e Processos

- O sistema tem como objetivo agilizar e aumentar a eficiência de questões do dia a dia de uma portaria, e facilitar a troca de funcionários caso necessário. 

## 2.1	Modelo de Negócio Proposto

![Diagrama_EntradaMorador(ToBe)](https://github.com/user-attachments/assets/db63a29d-9d27-494b-b44e-3bbee5cb810f)

![Diagrama_EntradaVisitante(ToBe)](https://github.com/user-attachments/assets/946e3e52-5126-4d0b-acb5-9fe709c0f465)

![Diagrama_EntradaEncomenda(ToBe)](https://github.com/user-attachments/assets/fb10aae6-6305-4991-8caa-9bab81718071)






## 2.2	Diagrama de Classes de Domínio

![Diagrama de classe de dominio (1)](https://github.com/user-attachments/assets/10dad5eb-bcb3-47b6-a0ec-727ea8295273)

[Elabore um dicionário de Dados do diagrama de Classes de Dominio – Tabela com Nome da Classe e breve descrição do classe]

# 3	Casos de Uso e Requisitos

## 3.1	Diagrama de Casos de Uso 

![Diagrama de caso de Uso](https://github.com/user-attachments/assets/6dce4358-75e4-4dd3-baeb-97d7ad56ec85)


## 3.2	Especificação do Cenário de Caso de Uso (opcional)

# Especificação de Casos de Uso - Sistema da Portaria

---

## Caso de Uso: Acessar Gravações

| **Nome do Caso de Uso** | Acessar Gravações |
|-------------------------|-------------------|
| ***Ator Principal***    | Porteiro |
| ***Ator Secundário***   | Sistema de Câmeras/Servidor de Gravações |
| ***Resumo***            | Este caso de uso descreve as etapas para o acesso e visualização das gravações de segurança no sistema da portaria. |
| ***Pré-Condição***      | Usuário autenticado e gravações previamente configuradas e armazenadas. |
| ***Pós Condição***      | A gravação selecionada é exibida e o acesso é registrado no log do sistema. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Usuário acessa a tela de visualização de gravações |  |
|                         | 2. Sistema solicita confirmação de credenciais e verifica autenticação |
| 3. Usuário seleciona a gravação desejada |  |
|                         | 4. Sistema recupera e exibe a gravação selecionada |
| 5. Usuário visualiza a gravação |  |
|                         | 6. Sistema registra o acesso e atualiza o log interno |
| **Fluxo Alternativo**   | --- |
| 1. Não há gravações disponíveis para o período requisitado |  |
|                         | 2. Sistema informa a ausência de registros e sugere outro período |
| **Fluxo de Exceção**    | --- |
| 1. Credenciais incorretas na tentativa de acesso |  |
|                         | 2. Sistema nega o acesso, exibe mensagem de erro e gera log da tentativa |
| **Restrições e Validações:** | 1. Acesso somente a perfis autorizados de visualização.<br>2. Integridade das gravações deve ser garantida. |

---

## Caso de Uso: Liberar Acesso

| **Nome do Caso de Uso** | Liberar Acesso |
|-------------------------|----------------|
| ***Ator Principal***    | Porteiro |
| ***Ator Secundário***   | Sistema de Controle de Acesso / Morador |
| ***Resumo***            | Este caso de uso descreve as etapas para que o porteiro libere o acesso de visitantes ou prestadores ao condomínio. |
| ***Pré-Condição***      | Porteiro autenticado e existência de identificação ou autorização prévia do visitante. |
| ***Pós Condição***      | Acesso liberado com registro do evento para auditoria. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Porteiro seleciona a opção de liberar acesso |  |
|                         | 2. Sistema solicita dados do visitante e/ou verificação de autorização |
| 3. Porteiro insere/seleciona os dados necessários |  |
|                         | 4. Sistema valida os dados e libera o acesso |
| 5. Porteiro confirma a operação |  |
|                         | 6. Sistema registra o evento e atualiza o log de acesso |
| **Fluxo Alternativo**   | --- |
| 1. Dados do visitante estão incompletos ou incorretos |  |
|                         | 2. Sistema exibe mensagem de erro e impede a liberação |
| **Fluxo de Exceção**    | --- |
| 1. Tentativa de liberação sem autenticação adequada |  |
|                         | 2. Sistema nega o acesso, informa o motivo e registra a tentativa |
| **Restrições e Validações:** | 1. Somente porteiros autenticados podem liberar o acesso.<br>2. Verificação obrigatória de autorização, quando aplicável. |

---

## Caso de Uso: Cadastrar Morador/Visitante

| **Nome do Caso de Uso** | Cadastrar Morador/Visitante |
|-------------------------|-----------------------------|
| ***Ator Principal***    | Administrador / Porteiro |
| ***Ator Secundário***   | Sistema de Cadastro |
| ***Resumo***            | Este caso de uso descreve as etapas para o cadastro de novos moradores ou visitantes no sistema da portaria. |
| ***Pré-Condição***      | Usuário autenticado com permissão para cadastro e formulário de cadastro definido. |
| ***Pós Condição***      | Dados do novo cadastro salvos e disponíveis para controle de acesso. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Usuário seleciona a opção de cadastro |  |
|                         | 2. Sistema exibe o formulário de cadastro |
| 3. Usuário preenche os dados (nome, documento, telefone, etc.) |  |
|                         | 4. Sistema valida os dados inseridos |
| 5. Usuário confirma o cadastro |  |
|                         | 6. Sistema registra os dados e exibe mensagem de confirmação |
| **Fluxo Alternativo**   | --- |
| 1. Dados inseridos estão incompletos ou inválidos |  |
|                         | 2. Sistema solicita correção dos dados antes de concluir o cadastro |
| **Fluxo de Exceção**    | --- |
| 1. Falha na comunicação com o banco de dados |  |
|                         | 2. Sistema exibe erro e gera log da exceção |
| **Restrições e Validações:** | 1. Dados devem estar conforme os formatos pré-definidos.<br>2. Apenas usuários autorizados podem realizar o cadastro. |

---

## Caso de Uso: Atualizar Cadastro

| **Nome do Caso de Uso** | Atualizar Cadastro |
|-------------------------|--------------------|
| ***Ator Principal***    | Administrador / Porteiro |
| ***Ator Secundário***   | Sistema de Cadastro |
| ***Resumo***            | Este caso de uso descreve as etapas para atualizar informações cadastrais de moradores ou visitantes. |
| ***Pré-Condição***      | Existência de cadastro prévio e usuário autenticado com permissão para edição. |
| ***Pós Condição***      | Dados atualizados e integridade do cadastro mantida. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Usuário acessa a opção de atualizar cadastro |  |
|                         | 2. Sistema exibe a lista de cadastros existentes |
| 3. Usuário seleciona o cadastro a ser alterado |  |
|                         | 4. Sistema apresenta os dados atuais para edição |
| 5. Usuário realiza as alterações necessárias |  |
|                         | 6. Sistema valida os dados atualizados |
| 7. Usuário confirma a atualização |  |
|                         | 8. Sistema salva as alterações e exibe confirmação |
| **Fluxo Alternativo**   | --- |
| 1. Dados inválidos são inseridos |  |
|                         | 2. Sistema solicita correção antes de concluir a atualização |
| **Fluxo de Exceção**    | --- |
| 1. Erro ao salvar alterações no banco |  |
|                         | 2. Sistema exibe mensagem de erro e gera log do incidente |
| **Restrições e Validações:** | 1. Apenas campos autorizados podem ser alterados.<br>2. Validação obrigatória dos dados para manter a integridade do cadastro. |

---

## Caso de Uso: Receber Encomenda

| **Nome do Caso de Uso** | Receber Encomenda |
|-------------------------|-------------------|
| ***Ator Principal***    | Porteiro |
| ***Ator Secundário***   | Sistema de Controle de Encomendas |
| ***Resumo***            | Este caso de uso descreve as etapas para registrar a chegada de encomendas destinadas aos moradores. |
| ***Pré-Condição***      | Porteiro autenticado e funcionalidade de registro de encomendas ativada. |
| ***Pós Condição***      | Encomenda registrada e, se configurado, notificação enviada ao destinatário. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Porteiro seleciona a opção de receber encomenda |  |
|                         | 2. Sistema solicita os dados da encomenda (remetente, destinatário, data, etc.) |
| 3. Porteiro insere as informações solicitadas |  |
|                         | 4. Sistema registra os dados e confirma o registro |
| 5. Porteiro finaliza o registro |  |
|                         | 6. Sistema envia notificação ao morador (quando aplicável) |
| **Fluxo Alternativo**   | --- |
| 1. Informações incompletas ou inválidas inseridas |  |
|                         | 2. Sistema solicita correção dos dados antes de proceder |
| **Fluxo de Exceção**    | --- |
| 1. Falha na comunicação com o banco de dados |  |
|                         | 2. Sistema exibe mensagem de erro e registra o incidente |
| **Restrições e Validações:** | 1. Dados obrigatórios devem ser fornecidos para o registro.<br>2. Cadastro do destinatário precisa estar atualizado. |

---

## Caso de Uso: Entrada/Saída Veículos

| **Nome do Caso de Uso**       | Entrada/Saída Veículos |
|-------------------------------|--------------------------------------------------|
| ***Ator Principal***          | Sistema Automatizado de Controle de Acesso Veicular (Reconhecimento Facial) |
| ***Ator Secundário***         | Banco de Dados, Câmeras de Reconhecimento Facial, Sensores de Proximidade |
| ***Resumo***                  | Este caso de uso descreve as etapas para registrar e controlar, de forma automática, a entrada e saída de veículos no condomínio utilizando o reconhecimento facial do condutor. |
| ***Pré-Condição***            | Condutor cadastrado ou previamente autorizado; Equipamentos (câmeras, sensores e módulos de reconhecimento facial) operacionais; Banco de dados atualizado com registros faciais autorizados. |
| ***Pós Condição***            | O evento de entrada ou saída é registrado automaticamente com a verificação facial, acionando a liberação ou bloqueio do acesso e atualizando o log do sistema. |
| **Fluxo Principal**           | --- |
| ***Ações do Ator***           | ***Ações do Sistema*** |
| 1. Sistema detecta a aproximação de um veículo através dos sensores. | |
| |2. Câmera de reconhecimento facial é ativada e captura a imagem do rosto do condutor. |
| 3. Módulo de reconhecimento facial processa a imagem e extrai os parâmetros do rosto. | |
| |4. Sistema consulta o banco de dados para verificar se o rosto capturado corresponde a um registro autorizado. |
|                               | 5. Se o rosto é reconhecido e autorizado, o sistema aciona o mecanismo da cancela para liberar o acesso. |
|                               | 6. Sistema registra automaticamente o evento (entrada ou saída) com data, hora e resultado da verificação. |
|                               | 7. Sistema retorna a cancela à posição inicial para aguardar o próximo veículo. |
| **Fluxo Alternativo**         | --- |
| 1. Se o reconhecimento facial não identificar o rosto ou o rosto não estiver autorizado. | |
| |2. Sistema mantém a cancela fechada e gera um alerta de segurança, registrando a tentativa no log. |
| **Fluxo de Exceção**          | --- |
| 1. Falha na captura ou processamento da imagem facial. | |
| |2. Sistema realiza nova tentativa de captura; se a falha persistir, registra o erro e alerta a equipe de manutenção. |
| **Restrições e Validações:**  | 1. A acurácia do reconhecimento depende de condições ambientais (iluminação, qualidade da câmera).<br>2. A stabilidade da conexão com o banco de dados é fundamental para uma verificação rápida.<br>3. Mecanismos de redundância e backup devem estar implementados para garantir a continuidade do serviço. |

---

## Caso de Uso: Reservar Áreas Comuns

| **Nome do Caso de Uso** | Reservar Áreas Comuns |
|-------------------------|-----------------------|
| ***Ator Principal***    | Morador |
| ***Ator Secundário***   | Sistema de Agendamento |
| ***Resumo***            | Este caso de uso descreve as etapas para que um morador reserve áreas comuns (salão de festas, quadras, etc.) para eventos ou uso pessoal. |
| ***Pré-Condição***      | Morador autenticado e disponibilidade confirmada pelo sistema para a área desejada. |
| ***Pós Condição***      | Reserva efetivada, registrada no sistema e notificada à administração. |
| **Fluxo Principal**     | --- |
| ***Ações do Ator***     | ***Ações do Sistema*** |
| 1. Morador acessa a opção de reservar áreas comuns |  |
|                         | 2. Sistema exibe a listagem de áreas disponíveis e seus horários |
| 3. Morador seleciona a área e informa data/horário desejados |  |
|                         | 4. Sistema valida a disponibilidade e confirma a reserva |
| 5. Morador confirma a reserva |  |
|                         | 6. Sistema registra a reserva, atualiza o calendário e envia notificações |
| **Fluxo Alternativo**   | --- |
| 1. Área não disponível no horário selecionado |  |
|                         | 2. Sistema informa a indisponibilidade e sugere horários alternativos |
| **Fluxo de Exceção**    | --- |
| 1. Erro na comunicação com o sistema de agendamento |  |
|                         | 2. Sistema exibe mensagem de erro e gera log do incidente |
| **Restrições e Validações:** | 1. Somente morador autenticado pode reservar.<br>2. Áreas devem estar previamente liberadas para agendamento. |



## 3.3	Diagrama de Estados
![Diagrama_de_estados_Encomenda](https://github.com/user-attachments/assets/02a39dd9-d226-41b3-8e6b-15a2fb482bf4)

![Diagrama_de_estados_Morador](https://github.com/user-attachments/assets/72fb979f-30f6-4228-aa0c-735514c49097)

![Diagrama_de_estados_Visitante](https://github.com/user-attachments/assets/0bad2824-2e6f-4550-8a7f-6edff4803d7d)



## 3.4	Protótipo
![Cadastro_morador](https://github.com/user-attachments/assets/4282d7c5-dec9-4114-aef2-a88ca0922e97)

![Registro_encomenda](https://github.com/user-attachments/assets/5aad50c0-ec9b-4b73-9e23-7ff472cb4409)

![Interface_scanner](https://github.com/user-attachments/assets/4a5b46ff-095e-4f10-935a-90da6d692811)

## 3.5	Requisitos Funcionais

| **ID**  | **RF** | **Descrição** |
| ------------- | ------------- |------------- |
| **RF2** | **Controle de Acesso** | Registrar visitantes e autorizar entrada utilizando reconhecimento facial. |
| **RF2** | **Cadastro de Moradores** | Permitir o cadastro e atualização de informações dos moradores. |
| **RF3** | **Registro de Biometria Facial** | Integrar dados faciais ao perfil dos moradores. |
| **RF4** | **Gerenciamento de Encomendas** | Registrar e notificar moradores sobre encomendas recebidas. |
| **RF5** | **Monitoramento de Áreas Comuns** | Gerenciar reservas e aluguel de áreas como salão de festas. | 
| **RF6** | **Acesso a Câmeras** | Permitir ao porteiro monitorar câmeras e acessar gravações. |
	

## 3.6	Requisitos Não Funcionais

| **ID** | **RNF** | **Descrição** | 
| ------------- | ------------- |------------- |
| **RF1** | **Segurança** | Proteger informações biométricas e pessoais contra acessos não autorizados. | 
| **RF2** | **Desempenho** | Garantir autenticação facial em até 2 segundos. | 
| **RF3** | **Escalabilidade** | Suportar aumento de dados e usuários sem perda de desempenho. | 
| **RF4** | **Disponibilidade** | Garantir funcionamento 99,9% do tempo, com recuperação rápida de falhas. | 
| **RF5** | **Usabilidade** | Oferecer interface simples e intuitiva para porteiros e moradores. |
		
		
		
		


# 4	Modelos de Projeto
[Para dois casos de uso que façam parte principal do negócio desenvolver os respectivos diagramas de sequencia]

Devem ser aplicados os padrões GRASP no desenvolvimento dos diagramas de sequência – devem ficar evidente a distribuição entre os objetos Fronteira, Controller e os Objetos Entidade que participam da realização dos casos de uso.

## 4.1 – Diagrama de Sequencia Casos de uso Cadastrar Morador/Visitante

![DiagramaDeSequencia(CadastrarMorador_Visitante)](https://github.com/user-attachments/assets/d66bd8a9-138c-4a4d-bd3d-ac9009e358fb)

## 4.2 – Diagrama de Sequencia Casos de uso Reservar áreas Comuns 

![ReservarAreaComum](https://github.com/user-attachments/assets/4c26f2f3-aed0-48d4-a702-cdc6a32c1737)


[Elaborar o Diagrama de Classes de Projeto a partir dos diagramas de sequencia]

## 4.3 Diagrama de Classes de Projeto
![Diagrama de Classe de Projeto](https://github.com/user-attachments/assets/b5f6e93f-e825-48b3-b966-e7627b59bbc4)



# 5	Modelos de Componentes

![image](https://github.com/user-attachments/assets/f9381e2b-c564-4b52-b5f6-d086008c4736)



# 6	Arquitetura em Camadas

![DiagramaDeArquiteturaEmCamadas](https://github.com/user-attachments/assets/805caf55-1876-4681-8502-619a0dbfc696)


# 7	Modelo de Implantação

![DiagramaDeModeloDeImplantação](https://github.com/user-attachments/assets/5630462e-2ca3-4c0b-876d-98a8039b06b0)

# 8 Diagrama de pacotes

![Diagrama_pacote](https://github.com/user-attachments/assets/362181e7-dd07-4ae4-a8e6-e267455ecb88)

# 9 Documentação de plano de teste.

Documentação de planos de teste

Objetivo:
	O objetivo desta documentação de planos de teste é criar métodos para testar o sistema e definis métricas que validem as funcionalidades do sistema. Os testes incluirão casos positivos e casos negativos, além de validações de regras de negócios.
Escopo:
	O projeto de testes a seguir será feito com base em no caso de uso “Cadastrar morador/visitante”. Também será abordado o cadastro de veículos pois esta relacionado com o cadastro de morador.

Abordagem:
	Como definido acima, a abordagem para gerar os testes será feita sobre os casos de uso, neste caso, apenas o caso de uso central. Os elementos fundamentais do caso serão apresentados em seguida para melhorar o entendimento de como os testes funcionaram.


Pré-condições do caso de uso:
	Porteiro esta logado no terminal da portaria.
Estória:
        O porteiro necessita cadastrar um novo morador no sistema do condomínio. O morador informa os dados pessoais corretamente, realiza tambem o cadastro de seu rosto. Além disso, ele cadastra as informações de seu veiculo no sistema
	
![image](https://github.com/user-attachments/assets/5f76ebab-f9bb-4f64-9302-24ea4f336143)

![image](https://github.com/user-attachments/assets/ac73889c-9e96-46d1-a011-b4738ff1e3ad)

![image](https://github.com/user-attachments/assets/7a319422-d4f8-4852-b564-e291fbaaf1df)







