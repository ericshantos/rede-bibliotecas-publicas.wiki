Para garantir uma estrutura organizada, segura e escalável para a rede de bibliotecas públicas, implementamos uma configuração de **VLANs (Virtual Local Area Networks)**. O uso de VLANs é crucial neste projeto, pois permite segmentar o tráfego de rede e isolar diferentes grupos de dispositivos, garantindo que usuários internos e externos possam acessar a rede de forma segura, sem interferir nas operações sensíveis dos sistemas internos.

#### Objetivo das VLANs no Contexto do Projeto

A estrutura das VLANs permite dividir a rede física de cada biblioteca em várias redes virtuais, separando logicamente os dispositivos de funcionários dos dispositivos de visitantes. Com isso, garantimos que:
1. **Segurança e Privacidade**: Os dados internos das bibliotecas ficam protegidos em uma VLAN dedicada para funcionários e dispositivos administrativos.
2. **Gerenciamento Eficiente de Tráfego**: O tráfego público de visitantes, como o acesso ao Wi-Fi, é isolado do tráfego de rede interna, reduzindo o risco de congestionamento e melhorando a estabilidade da rede.
3. **Flexibilidade e Expansão**: Novos dispositivos ou segmentos podem ser facilmente adicionados à rede com configurações VLAN sem necessidade de alterar a infraestrutura física.

#### Estrutura de VLANs
Para a rede de bibliotecas públicas, optamos por uma configuração com três VLANs principais:
- **VLAN 10 – Funcionários**: Dedicada aos dispositivos internos das bibliotecas, como computadores de funcionários, telefones IP e impressoras. Isso garante que esses dispositivos possam se comunicar entre si e acessar recursos internos sem exposição ao tráfego de visitantes.
- **VLAN 20 – Público**: Designada para o Wi-Fi gratuito e outros dispositivos de visitantes. Essa VLAN isola completamente o tráfego público, garantindo que os usuários não tenham acesso aos recursos internos da biblioteca.
- **VLAN 99 – Gerenciamento**: Reservada para a administração e monitoramento de dispositivos de rede, como switches e roteadores. Isso permite um gerenciamento seguro e centralizado da rede, facilitando a administração e monitoramento sem interferências.

#### Configuração de Trunking
Para conectar as VLANs entre as diferentes unidades das bibliotecas, usamos **links de trunking** nos switches principais. O trunking permite que múltiplas VLANs trafeguem sobre um único link físico, essencial para:
- **Economia de Cabos e Infraestrutura Física**: Em vez de conectar fisicamente cada VLAN com seu próprio cabo, o trunking permite que todas as VLANs trafeguem no mesmo link, simplificando a estrutura de cabos.
- **Comunicação Inter-Bibliotecas**: O trunking permite que as VLANs de cada unidade de biblioteca se comuniquem entre si por meio de links de backbone. Assim, os dispositivos de funcionários em qualquer unidade de biblioteca podem acessar recursos compartilhados, como sistemas de gerenciamento de acervos e comunicação entre equipes, sem comprometer a segurança.

#### Exemplo de Configuração no Cisco Packet Tracer
No Cisco Packet Tracer, a configuração das VLANs e o trunking segue uma série de etapas para garantir que cada dispositivo esteja corretamente alocado em sua respectiva VLAN.

1. **Configuração das VLANs em Cada Switch**:
   - Nos switches de cada unidade de biblioteca, criamos as VLANs com os comandos apropriados. Por exemplo:
     ```plaintext
     Switch(config)# vlan 10
     Switch(config-vlan)# name FUNCIONARIOS
     Switch(config)# vlan 20
     Switch(config-vlan)# name PUBLICO
     Switch(config)# vlan 99
     Switch(config-vlan)# name GERENCIAMENTO
     ```
2. **Atribuição de Portas às VLANs**:
   - Cada porta do switch é configurada de acordo com o tipo de dispositivo que está conectado a ela. Exemplo:
     ```plaintext
     Switch(config)# interface fastethernet 0/1
     Switch(config-if)# switchport mode access
     Switch(config-if)# switchport access vlan 10
     ```
   - Esse comando configura a porta FastEthernet 0/1 para a VLAN 10, garantindo que qualquer dispositivo conectado a essa porta seja automaticamente incluído na VLAN de funcionários.

3. **Configuração de Links Trunk Entre Switches**:
   - Para conectar as VLANs entre os switches de cada unidade de biblioteca e o switch principal da rede, configuramos as interfaces trunk, permitindo o tráfego de múltiplas VLANs:
     ```plaintext
     Switch(config)# interface gigabitethernet 0/1
     Switch(config-if)# switchport mode trunk
     Switch(config-if)# switchport trunk allowed vlan 10,20,99
     ```
   - Esse comando configura a interface GigabitEthernet 0/1 como um link trunk, permitindo que as VLANs 10, 20 e 99 trafeguem entre switches, garantindo comunicação entre dispositivos de funcionários e visitantes dentro e entre bibliotecas.

4. **Configuração do Roteamento Entre VLANs**:
   - Embora cada VLAN opere como uma rede virtual isolada, configuramos roteamento entre VLANs para permitir que os dispositivos administrativos se comuniquem entre as bibliotecas e acessos restritos aos dispositivos de gerenciamento.

#### Benefícios do Uso de VLANs no Projeto
O uso de VLANs traz uma série de benefícios diretos para a rede de bibliotecas públicas:
- **Segurança Reforçada**: Ao isolar o tráfego de visitantes e funcionários, reduzimos riscos de segurança, protegendo dispositivos e dados sensíveis das bibliotecas contra acessos não autorizados.
- **Estabilidade e Performance da Rede**: A segmentação da rede evita congestionamentos e permite um gerenciamento eficiente, já que o tráfego público não impacta o funcionamento dos sistemas internos.
- **Expansão Simplificada**: Com VLANs, adicionar novos dispositivos ou até novas unidades de biblioteca é simples, sem necessidade de reformulação da infraestrutura física.
- **Gerenciamento Centralizado**: A VLAN de gerenciamento (VLAN 99) permite monitoramento e administração remotos dos dispositivos, simplificando a manutenção e segurança da rede.

#### Analogia para Compreensão
Para entender a importância das VLANs no contexto do projeto, pense nas VLANs como corredores de um prédio com áreas específicas para diferentes propósitos:
- **Corredor dos Funcionários** (VLAN 10): Exclusivo para funcionários, com acesso a áreas administrativas e sistemas internos.
- **Corredor do Público** (VLAN 20): Acesso controlado para o público, sem permissão para acessar áreas administrativas.
- **Corredor de Manutenção** (VLAN 99): Usado pela equipe de TI para monitoramento e administração de todo o prédio, sem interferência do público ou funcionários.

Essa estrutura de VLANs permite que cada grupo use a rede sem interferir nos outros, com a segurança de que todos estão isolados e protegidos.

### Conclusão
A configuração de VLANs e trunking é um dos pilares do projeto de rede de bibliotecas públicas, oferecendo segurança, flexibilidade e eficiência. Esta estruturação facilita o gerenciamento de rede, melhora o desempenho e oferece um ambiente seguro para que a biblioteca possa atender tanto as necessidades administrativas quanto o acesso público.