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

[Descrever dois casos de uso de negócio]
Tabela 3 - Descrição do caso de uso
Ator	
Pré-condições	
Fluxo básico	
Fluxo alternativo 1	
...	
Fluxo alternativo n	
Pós condições	

[Pode ser substituído por um diagrama de sequência – mostrando interação entre Ator e Sistema]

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

## 4.1 – Diagrama de Sequencia Casos de uso X 

## 4.2 – Diagrama de Sequencia Casos de uso Y 



[Elaborar o Diagrama de Classes de Projeto a partir dos diagramas de sequencia]

## 4.3 Diagrama de Classes de Projeto
![Diagrama de Classe de Projeto](https://github.com/user-attachments/assets/b5f6e93f-e825-48b3-b966-e7627b59bbc4)



# 5	Modelos de Componentes
[Colocar aqui o diagrama de componentes desenvolvidos a partir dos Modelos de Projeto]
Figura 4 – Diagrama de Componentes

[explicitar a especificação da interface implementada pelo componente de software no modelo]

# 6	Arquitetura em Camadas
[explicitar a divisão em camadas lógicas e a distribuição dos componentes e módulos em cada camada]

# 7	Modelo de Implantação
Elaborar um diagrama de Deployment para o projeto apresentando a tecnologia que será utilizada em cada camada da arquitetura

Figura X – Diagrama de Deployment