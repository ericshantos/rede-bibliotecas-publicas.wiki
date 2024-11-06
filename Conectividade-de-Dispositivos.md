A conectividade dos dispositivos nas bibliotecas públicas foi projetada para garantir que todos os equipamentos – incluindo computadores públicos, computadores de funcionários, impressoras e telefones IP – estejam interligados e tenham acesso tanto aos recursos internos quanto à internet. Abaixo detalhamos como cada tipo de dispositivo está conectado à rede e quais protocolos foram utilizados para garantir uma comunicação eficiente e segura.

#### 1. **Computadores Públicos e de Funcionários**
Os computadores são conectados à rede de forma distribuída e organizada:
   - **Conexão Física via Ethernet**: Os computadores de cada biblioteca são conectados via cabos Ethernet, usando portas Ethernet disponíveis nos switches de cada unidade. A conexão por cabo foi escolhida pela estabilidade e segurança que oferece, especialmente para os computadores de funcionários que precisam acessar sistemas administrativos e informações sensíveis.

   - **Protocolos Usados**:
      - **DHCP (Dynamic Host Configuration Protocol)**: O DHCP é utilizado para configurar endereços IP de forma dinâmica nos computadores públicos e de funcionários. Isso simplifica a administração da rede, evitando a necessidade de configuração manual de IPs e permitindo que os dispositivos se conectem automaticamente à rede ao serem ligados.

      - **VLANs para Segmentação**: Os computadores são divididos em VLANs separadas para isolar o tráfego dos funcionários e dos visitantes, conforme discutido. A segmentação protege os dados internos da biblioteca e oferece uma experiência de navegação segura para o público.

#### 2. **Impressoras**
Cada biblioteca conta com uma impressora que pode ser acessada tanto pelos funcionários quanto pelos computadores públicos:
   - **Conexão e Acesso à Impressora**:
      - As impressoras estão conectadas à rede através dos switches e são configuradas para permitir acesso por diferentes VLANs (pública e interna), com controle de permissões para assegurar o uso adequado. 

   - **Protocolos Usados**:
      - **DHCP**: O endereço IP da impressora é definido via DHCP para facilitar a administração e permitir o monitoramento centralizado da rede.
      - **LPD/LPR (Line Printer Daemon Protocol / Line Printer Remote Protocol)**: Protocolos de impressão padrão para comunicação entre dispositivos de rede e impressoras. O LPD/LPR permite que os usuários imprimam documentos a partir de qualquer dispositivo conectado, tanto do espaço público quanto do administrativo.

#### 3. **Telefones IP**

Os telefones IP, essenciais para comunicação entre bibliotecas e atendimento ao público, também são integrados na rede:

   - **Conexão Física e VLANs**: Telefones IP são conectados via Ethernet e recebem uma VLAN própria para assegurar que o tráfego de voz seja separado do tráfego de dados. Isso ajuda a manter a qualidade de serviço (QoS) da rede de telefonia, reduzindo a interferência.
   - **Protocolos Usados**:
      - **SIP (Session Initiation Protocol)**: Protocolo usado para iniciar, manter e encerrar chamadas de voz e vídeo na rede IP. O SIP é essencial para a comunicação entre os dispositivos de telefonia da biblioteca.
      - **DHCP para IP Dinâmico**: Os telefones recebem endereços IP automaticamente via DHCP, simplificando o gerenciamento de dispositivos e facilitando a adição de novos aparelhos.
      - **QoS (Quality of Service)**: Para manter a qualidade das chamadas de voz, QoS é configurado para priorizar o tráfego de voz sobre o tráfego de dados, garantindo que as chamadas não sofram atrasos ou interrupções.

#### 4. **Dispositivos Móveis dos Usuários (Wi-Fi Público)**

Para garantir acesso gratuito à internet, os visitantes podem conectar seus dispositivos móveis à rede Wi-Fi:
   - **Configuração de Wi-Fi e Segmentação**:
      - A rede Wi-Fi é configurada exclusivamente para visitantes, com um SSID específico e autenticação para proteger o acesso.
      - **VLAN Pública**: Os dispositivos dos visitantes são automaticamente colocados na VLAN pública, o que isola seu tráfego do tráfego interno da biblioteca, protegendo a rede contra acessos não autorizados a recursos internos.
   - **Protocolos Usados**:
      - **DHCP**: O DHCP configura os IPs dos dispositivos móveis dos visitantes de forma dinâmica, assegurando que novos dispositivos possam se conectar sem intervenção administrativa.
      - **WPA2**: Para proteger a rede Wi-Fi contra acessos não autorizados, o WPA2 é implementado, garantindo criptografia robusta para todos os dados trafegados na rede pública.

### Resumo dos Benefícios da Configuração de Conectividade

A configuração descrita oferece:
- **Segurança**: A segmentação via VLAN e o uso de protocolos seguros como WPA2 e SIP garantem que o tráfego seja isolado e protegido.
- **Flexibilidade**: Com o DHCP configurado em todas as VLANs, novos dispositivos podem ser facilmente integrados sem a necessidade de configuração manual de endereços IP.
- **Qualidade de Serviço**: O uso de QoS para o tráfego de voz assegura chamadas claras e sem interferência, enquanto a VLAN pública garante que o tráfego dos visitantes não impacte o desempenho da rede interna.

Essa abordagem integrada e segmentada atende às necessidades da rede das bibliotecas públicas, proporcionando conectividade segura, eficiente e de alta qualidade para todos os dispositivos e usuários.