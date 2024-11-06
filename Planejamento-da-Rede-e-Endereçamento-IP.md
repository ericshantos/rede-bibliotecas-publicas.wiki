#### Escolha da Classe de Rede e Máscara de Sub-rede
Para o projeto da rede de bibliotecas públicas, foi decidido utilizar uma rede privada de **Classe B** com o endereço inicial **172.16.0.0** e uma máscara de sub-rede **/12**. A escolha foi feita considerando os seguintes pontos:

1. **Escalabilidade**: A rede precisa acomodar dispositivos fixos (computadores e impressoras) e dispositivos dos usuários (telefones móveis conectados à rede Wi-Fi pública). A Classe B com máscara /12 oferece mais de 1 milhão de endereços IP, permitindo que a rede seja expandida para novas bibliotecas ou unidades e suporte a conexão de dispositivos móveis.

2. **Máscara de Sub-rede /12**: Essa máscara possibilita subdivisões e permite separar a rede em sub-redes para cada biblioteca, assim como em VLANs internas e externas, otimizando a segurança e o desempenho.

#### Protocolo DHCP e Endereçamento Dinâmico
O **protocolo DHCP** será empregado para fornecer endereçamento dinâmico. Essa configuração é essencial para uma rede que oferece Wi-Fi gratuito ao público.

- **Benefícios do DHCP para a Rede**:
  - **Distribuição Automática de IPs**: O DHCP atribui IPs automaticamente a cada dispositivo, evitando conflitos de IP e facilitando a administração de uma rede com grande quantidade de dispositivos temporários, como celulares e laptops de usuários.
  - **Facilidade de Expansão**: À medida que novas bibliotecas ou dispositivos são adicionados, o DHCP gerencia automaticamente os IPs dentro da faixa, sem necessidade de configuração manual.
  - **Simplificação para Dispositivos Móveis**: Como muitos dispositivos móveis vão se conectar temporariamente, o DHCP facilita a gestão dos IPs, liberando e reassinando endereços conforme necessário.

#### VLANs e Segmentação de Rede
As **VLANs (Virtual Local Area Networks)** são usadas para segmentar o tráfego de diferentes tipos de dispositivos e garantir que as áreas públicas e internas da rede fiquem isoladas.

- **Benefícios das VLANs para a Rede de Bibliotecas**:
  - **Isolamento de Tráfego**: A rede interna (comunicação entre funcionários e dispositivos administrativos) será separada da rede pública de Wi-Fi, evitando que os dispositivos móveis dos usuários afetem o tráfego e a segurança dos sistemas internos.
  - **Organização e Controle de Acesso**: Dispositivos como computadores públicos, impressoras e telefones IP serão organizados em VLANs específicas, cada uma com políticas de acesso adequadas.
  - **Exemplo Prático**: Em cada biblioteca, os dispositivos dos funcionários estão em uma VLAN interna com acesso ao sistema de gerenciamento, enquanto os dispositivos móveis dos visitantes estão em uma VLAN externa, apenas com acesso à internet.

#### Considerações Finais
A escolha da Classe B com máscara de sub-rede /12 e o uso de DHCP e VLANs criam uma rede eficiente e escalável para as bibliotecas públicas. A rede suporta uma grande quantidade de dispositivos móveis, segmenta o tráfego entre usuários e funcionários e proporciona uma experiência segura e organizada. Isso garante uma infraestrutura sustentável e segura para as necessidades futuras das bibliotecas.