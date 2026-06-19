# Inova Tech Soluções

## Sobre o projeo 
Este projeto foi desenvolvido com o objetivo de terminar a materia de SOP

---

### Contextualização 
Após a migração bem-sucedida do servidor de arquivos para Linux, a gestão da InovaTech Soluções percebeu a necessidade de fortalecer a segurança de sua rede.
Com o aumento do trabalho remoto, tornou-se crucial garantir que os colaboradores acessem os recursos internos de forma segura e que o servidor esteja protegido contra ameaças externas.

Atualmente, a empresa não possui:
* Uma política de firewall robusta;
* Um método seguro para acesso remoto;
* Uma Política de Segurança da Informação, PSI, formal.
Essa situação deixa a empresa vulnerável a ataques e à não conformidade com legislações como a LGPD.

---

### Resultados Esperados 
Ao final do projeto, cada equipe deverá entregar:
* Um relatório de análise de vulnerabilidades do servidor.
* O firewall do servidor Linux configurado, com as regras documentadas e justificadas.
* Um servidor VPN funcional, acompanhado de um guia de instalação e configuração para o cliente, funcionário remoto.
* Um documento formal de Política de Segurança da Informação, PSI.
* Uma apresentação final consolidando todas as soluções implementadas e as recomendações de segurança para a empresa.

    Clique aqui para acessar a Apresentação do Projeto no Canva
  👉 [apresentação](https://canva.link/u5ka48v14pjaqtt)

## 🚀 Visão Geral do Projeto

O projeto foi dividido em quatro pilares fundamentais de engenharia cibernética
1. **Blindagem de Acesso (SSH):** Proteção da porta de gerência do servidor contra invasões e automações maliciosas
2. **Filtro de Rede Perimetral (Firewall):** Implementação de uma postura restritiva onde todo tráfego de entrada não autorizado é bloqueado por padrão
3. **Rede Privada Virtual (VPN):** Criação de uma infraestrutura de chaves de segurança para interligar funcionários em Home Office
4. **Política de Segurança da Informação (PSI):** Diretrizes e normas de conduta para orientar a equipe no uso consciente dos ativos da empresa.

---

## 🛡️ 1. Blindagem do Acesso Gerencial

Para mitigar ataques de adivinhação de senhas (força bruta) e o sequestro de sessões, alteramos a estrutura do arquivo principal de configuração de acesso remoto

* **Porta Customizada:** O acesso foi movido da porta padrão para a porta 830, reduzindo a visibilidade contra varreduras automáticas na internet
* **Bloqueio do Administrador:** Foi proibido o login remoto direto com o usuário "root", eliminando o principal alvo de criminosos virtuais
* **Grupo Restrito:** O túnel de acesso foi limitado exclusivamente aos usuários pertencentes ao grupo de segurança autorizado

---

## 🧱 2. Filtro de Rede Perimetral

Adotamos o modelo de **Segurança Mínima**, aplicando o princípio do bloqueio por padrão. O servidor está configurado para barrar qualquer tentativa de entrada externa, permitindo apenas conexões para serviços essenciais da empresa:

* **Controle de Tentativas:** Ativação de um limite de taxa na porta 830. Caso um endereço tente errar a senha sucessivas vezes, ele é temporariamente travado pelo sistema
* **Serviços Liberados:** Apenas portas cruciais como o Servidor de Arquivos interno, tráfego web seguro (HTTPS - Porta 443) e o canal da Rede Privada (Porta 1194) estão acessíveis internas ou externamente
* **Saída Livre:** O servidor tem permissão para efetuar conexões externas apenas para realizar atualizações de sistema e segurança.

---

## 🔑 3. Infraestrutura da Rede Privada (VPN)

Para garantir que os dados trafeguem de forma criptografada entre os computadores dos funcionários remotos e o servidor da empresa, estruturamos uma Infraestrutura de Chaves Públicas:

* **Autoridade Certificadora:** Criação de um "cartório digital" interno para assinar e validar a identidade de cada colaborador.
* **Criptografia Forte:** Emprego de chaves assimétricas de 2048 bits para garantir confidencialidade absoluta.
* **Segurança Avançada:** Implementação de mecanismos de troca segura de chaves que impedem a leitura de dados antigos mesmo se uma chave atual for comprometida no futuro.
* **Perfil Unificado:** Automatização da entrega de chaves em um formato portátil (`.ovpn`), permitindo que o funcionário configure seu acesso com apenas um clique.

---

## 📄 4. Política de Segurança da Informação (PSI)

A segurança técnica é complementada pelo pilar normativo que dita o comportamento seguro da equipe humana:

* **Responsabilidade:** Regulamentação do uso de computadores corporativos, proibindo o compartilhamento de senhas e acessos com terceiros ou familiares.
* **Higiene Digital:** Normas rígidas contra a abertura de links ou anexos suspeitos recebidos por e-mail, evitando contaminações na rede interna.
* **Classificação de Dados:** Divisão das informações da empresa em níveis (Pública, Interna e Restrita) para garantir que dados financeiros e de clientes tenham monitoramento e proteção máxima.

