# Modelo C4

* **Contexto:** No nível de Contexto é descrito a visão geral do sistema e sua relação com cada sistema ou usuário.

![KeyCopy](https://github.com/user-attachments/assets/f119f9c3-07bf-4dd8-9242-968556e8ca83)

* **Contêiner:** No nível de Contêiner é detalhado os principais componentes de software que configura o software. 

![KeyCopy1](https://github.com/user-attachments/assets/0316c05e-e699-45ab-9f02-604ab41c8e13)

![KeyCopy2](https://github.com/user-attachments/assets/25f0fa39-fd10-43e0-b7bb-2ce06c8daa07)

# Casos de Uso

![image](https://github.com/user-attachments/assets/88018647-856d-40c6-89c8-b39a36cfedc2)

## Atores

1. **Usuário**
   * O indivíduo que interage com o sistema para realizar ações como gravar, emular ou formatar cartões NFC.

2. **Sistema**
   * O componente central responsável por processar as solicitações do usuário, coordenar os dispositivos IoT, validar acessos e armazenar dados.

3. **Dispositivos IoT**

     - Captura o UID dos cartões ou tags NFC.
     - Valida o acesso do usuário utilizando biometria.
     - Armazena os dados dos cartões NFC copiados e os disponibiliza para emulação.

---

## Casos de Uso

1. **Gravar Cartão NFC**
   - **Descrição:** Permite copiar os dados de um cartão NFC e armazená-los no módulo de cartão SD.
   - **Fluxo:**
     1. O usuário solicita a gravação de um cartão NFC.
     2. O sistema solicita validação biométrica através do leitor de digital.
     3. Após validação, o sensor NFC captura o UID do cartão.
     4. O sistema grava os dados no módulo de cartão SD.

2. **Emular Cartão NFC**
   - **Descrição:** Permite emular um cartão NFC previamente armazenado.
   - **Fluxo:**
     1. O usuário solicita a emulação de um cartão NFC.
     2. O sistema solicita validação biométrica.
     3. Após validação, o sistema lê os dados do cartão armazenado no módulo de cartão SD.
     4. O sensor NFC emula o cartão selecionado.

3. **Formatar Sistema**
   - **Descrição:** Permite apagar todos os dados armazenados no módulo de cartão SD, formatando o sistema.
   - **Fluxo:**
     1. O usuário solicita a formatação do sistema.
     3. Todos os dados armazenados no cartão SD e de biometria são apagados.

---

### Interações no Diagrama

1. **Usuário ↔ Sistema**
   - O usuário interage diretamente com o sistema para iniciar solicitações como gravar, emular ou formatar cartões NFC.
   - O sistema fornece feedback sobre as ações realizadas.

2. **Sistema ↔ Dispositivos IoT**
   - **Sensor NFC:**
     - Utilizado para capturar o UID de cartões NFC durante o processo de gravação e para emular cartões durante a operação de emulação.
   - **Leitor de Digital:**
     - Realiza a validação biométrica do usuário antes de gravar ou emular um cartão.
   - **Módulo de Cartão SD:**
     - Armazena os dados dos cartões NFC durante a gravação e os recupera para emulação.

Este diagrama e sua descrição detalham como os atores e dispositivos interagem para realizar os principais casos de uso do sistema.

## Requisitos

### Requisitos Funcionais (RF):
* Leitura de Cartão NFC: O sistema deve ser capaz de ler os dados de um cartão de acesso via tecnologia NFC.
* Cópia de Chave de Acesso: Deve permitir a cópia da chave de acesso contida no cartão lido para armazenamento no sistema.
* Armazenamento Seguro: Os dados das chaves de acesso copiadas devem ser armazenados de forma segura e criptografada para evitar acesso não autorizado.
* Autenticação de Acesso: Deve ser implementado um mecanismo de autenticação biométrica para garantir que apenas usuários autorizados possam utilizar o sistema para copiar chaves de acesso.

### Requisitos Não-Funcionais (RNF):
* Desempenho: Deve apresentar desempenho rápido e eficiente na leitura e cópia de chaves de acesso.
* Interface de Usuário Intuitiva: Deve possuir uma interface de usuário intuitiva e amigável para facilitar o processo de leitura e cópia de chaves de acesso.
* Compatibilidade: O sistema deve ser compatível com Cartões NFC do protocolo [MiFare classic 1-4K](https://www.nxp.com/products/rfid-nfc/mifare-hf/mifare-classic/mifare-classic-ev1-1k-4k:MF1S50YYX_V1).
* Confiabilidade: O sistema deve ser confiável e estar disponível sempre que necessário, minimizando o tempo de inatividade.
* Usabilidade: A interface de usuário deve ser projetada de forma a facilitar o uso por parte dos operadores, com recursos de feedback e orientação adequados.
* Normas e Regulamentações: O sistema deve estar em conformidade com as normas e regulamentações relevantes de segurança e privacidade de dados.



