No projeto de rede das bibliotecas públicas, o **roteamento e a conectividade** entre as unidades é um ponto crítico para garantir a eficiência na comunicação e no compartilhamento de dados entre elas. Abaixo, detalhamos o planejamento e as configurações de roteamento adotadas, com uma análise dos meios e tecnologias escolhidas para interligar as unidades de forma eficiente e segura.

#### Objetivo do Roteamento na Rede de Bibliotecas
O roteamento foi configurado com o intuito de:
1. **Estabelecer uma Comunicação Direta entre as Unidades**: Permitir que as unidades das bibliotecas possam compartilhar informações e recursos, como o sistema de gerenciamento de acervo e dados de usuários, de forma centralizada.
2. **Segurança e Isolamento por VLAN**: Com o uso de VLANs, cada biblioteca mantém a segurança de seu tráfego interno, enquanto o roteamento permite o controle de acesso entre as unidades de rede.
3. **Eficiência e Controle do Tráfego**: O roteamento é configurado para otimizar a troca de dados entre bibliotecas e evitar congestionamento, garantindo que cada segmento da rede esteja devidamente isolado e controlado.

#### Meio de Comunicação entre as Bibliotecas
Para conectar as cinco unidades de bibliotecas, adotamos uma estrutura de **conexão WAN (Wide Area Network)**, baseada em uma **infraestrutura de fibra óptica**. A fibra óptica é ideal para este projeto, pois oferece:
- **Alta Velocidade de Transmissão**: Capaz de suportar um grande volume de tráfego de dados, ideal para a troca de informações e acesso a sistemas entre as bibliotecas.
- **Largura de Banda Ampla**: Reduz o risco de congestionamento e garante uma conexão estável, mesmo em horários de pico.
- **Segurança**: A fibra óptica é menos suscetível a interferências eletromagnéticas, proporcionando uma transmissão de dados segura e de alta qualidade.

A escolha pela fibra óptica para interconectar as bibliotecas é baseada nas vantagens mencionadas e na possibilidade de expansão futura. Como discutido, o projeto pode ser ampliado com a adição de novas bibliotecas, e a fibra óptica oferece a flexibilidade necessária para acomodar essa expansão sem a necessidade de grandes mudanças na infraestrutura.

#### Configuração de Roteamento e Protocolo Utilizado
A estrutura de roteamento adotada foi planejada para manter a comunicação eficiente e centralizada entre as unidades. Usamos o protocolo **OSPF (Open Shortest Path First)**, um protocolo de roteamento dinâmico que oferece:
- **Adaptabilidade**: O OSPF se ajusta automaticamente a mudanças na rede, ideal para um ambiente em que novas unidades ou dispositivos possam ser adicionados com frequência.
- **Roteamento Baseado em Custo e Métrica**: O protocolo escolhe o caminho mais curto para o tráfego, garantindo uma conexão rápida e eficiente entre as unidades de rede.
- **Segmentação por Áreas**: O OSPF permite segmentar a rede em áreas, possibilitando um controle mais granular do tráfego e facilitando o gerenciamento da rede conforme ela se expande.

Cada unidade de biblioteca é configurada como uma área específica no OSPF, facilitando o isolamento e o controle de tráfego entre as unidades. As áreas OSPF são organizadas em uma estrutura hierárquica:
1. **Área de Backbone (Área 0)**: Esta área central conecta todas as bibliotecas e serve como o backbone para toda a rede.
2. **Áreas Locais para Cada Biblioteca**: Cada biblioteca é configurada como uma área específica no OSPF, possibilitando um isolamento lógico e facilitando o gerenciamento de tráfego local.

#### Configuração de Roteamento Entre as VLANs e as Bibliotecas
O roteamento entre as VLANs foi implementado usando o conceito de **roteamento entre VLANs (Inter-VLAN Routing)**. O roteamento entre VLANs permite que diferentes redes VLAN dentro de cada biblioteca se comuniquem com as redes VLAN de outras bibliotecas, conforme necessário. Isso garante:
- **Isolamento Seguro entre Tráfego Público e Interno**: O tráfego dos visitantes que acessam o Wi-Fi nas bibliotecas (VLAN Pública) é mantido separado do tráfego dos dispositivos de funcionários e dos dispositivos de gerenciamento.
- **Acesso Controlado a Recursos Compartilhados**: Dispositivos administrativos nas VLANs de funcionários podem acessar recursos compartilhados, como o sistema de gerenciamento de acervo, de qualquer unidade, sem comprometer a segurança.

#### Benefícios da Configuração de Roteamento para a Rede de Bibliotecas Públicas
A configuração de roteamento e conectividade adotada oferece diversos benefícios que suportam o funcionamento seguro e eficiente da rede:
- **Facilidade de Gerenciamento e Expansão**: Com o uso do OSPF e a estrutura de áreas, a rede pode facilmente suportar novas bibliotecas ou dispositivos, mantendo um controle centralizado do tráfego.
- **Redução de Latência e Congestionamento**: A escolha da fibra óptica e do protocolo OSPF permite uma comunicação rápida e eficiente entre unidades, minimizando o impacto de latência e congestionamento.
- **Segurança e Segmentação de Tráfego**: O roteamento entre VLANs e a estrutura OSPF garantem que o tráfego entre as VLANs internas e de visitantes permaneça isolado e seguro, minimizando o risco de acesso não autorizado.

#### Analogia para Compreensão
Para entender melhor a estrutura de roteamento, imagine que cada biblioteca é como uma filial de uma grande organização. O **OSPF** age como uma rede rodoviária, onde cada filial (ou biblioteca) está conectada à matriz (o backbone) por estradas principais, facilitando o fluxo de informações entre as unidades. Cada estrada possui um limite de acesso, garantindo que apenas veículos autorizados possam transitar entre áreas reservadas para funcionários, visitantes e manutenção.

### Conclusão
O roteamento e a conectividade entre as bibliotecas foram cuidadosamente planejados para garantir que as bibliotecas compartilhem dados e recursos de forma segura e eficiente. A escolha do protocolo OSPF e da fibra óptica para conexão entre as unidades foi fundamentada nas necessidades de expansão futura, segurança e estabilidade.