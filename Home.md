Welcome to the Mitro-Carros- wiki!

🧭 Visão Geral do Sistema

Este projeto é composto por dois microsserviços principais que trabalham de forma integrada para gerenciar cadastros de emissores e locações de veículos.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Visão Geral do Sistema</h1>
<p>Este projeto é composto por dois microsserviços principais que trabalham de forma integrada para gerenciar <strong>cadastros de emissores</strong> e <strong>locações de veículos</strong>.</p>
<hr>
<h2>🧱 Estrutura de Microsserviços</h2>
<h3><strong>1️⃣ BusinessInfo API</strong></h3>
<p>Responsável por centralizar os <strong>cadastros de emissores</strong>, seus respectivos <strong>veículos</strong>, e manter a relação entre cada emissor e sua frota.</p>
<ul>
<li>
<p><strong>Responsabilidades:</strong></p>
<ul>
<li>
<p>Cadastro e atualização de emissores.</p>
</li>
<li>
<p>Cadastro e gestão de veículos.</p>
</li>
<li>
<p>Exposição de endpoints públicos para consulta de veículos por emissor.</p>
</li>
<li>
<p>Armazenamento das informações de vínculo entre veículos e emissores e seus respectivos responsavéis.</p>
</li>
</ul>
</li>
<li>
<p><strong>Principais endpoints:</strong></p>
<pre><code>POST/api/v1/company
POST/api/v1/issuer
GET /api/v1/list-issuers
POST/api/v1/vehicles
</code></pre>
</li>
</ul>
<hr>
<h3><strong>2️⃣ MitroVehicle API</strong></h3>
<p>Responsável por <strong>gerenciar a locação de veículos</strong> disponíveis no sistema, consumindo informações de veículos vindas da BusinessInfo API.</p>
<ul>
<li>
<p><strong>Responsabilidades:</strong></p>
<ul>
<li>
<p>Controle de locações (reserva, retirada, devolução).</p>
</li>
<li>
<p>Consulta de disponibilidade de veículos.</p>
</li>
<li>
<p>Integração com a BusinessInfo API para validar dados dos veículos.</p>
</li>
<li>
<p>Persistência de informações de cliente e histórico de locações.</p>
</li>
</ul>
</li>
<li>
<p><strong>Principais endpoints:</strong></p>
<pre><code>POST /api/rental/start
POST /api/rental/end
GET /api/rental/history/{customerId}
</code></pre>
</li>
</ul>
<hr>
<h2>🔗 Integração entre os Microsserviços</h2>
<p>O fluxo de comunicação segue o padrão <strong>Request/Response via HTTP REST</strong>:</p>
<pre><code class="language-mermaid">sequenceDiagram
    participant Cliente as Cliente Final
    participant MitroVehicle as MitroVehicle API
    participant BusinessInfo as BusinessInfo API
    participant DB1 as Banco de Dados (BusinessInfo)
    participant DB2 as Banco de Dados (MitroVehicle)

    Cliente-&gt;&gt;MitroVehicle: Solicita locação de veículo
    MitroVehicle-&gt;&gt;BusinessInfo: Consulta dados do veículo e emissor
    BusinessInfo-&gt;&gt;DB1: Recupera informações
    BusinessInfo--&gt;&gt;MitroVehicle: Retorna dados do veículo
    MitroVehicle-&gt;&gt;DB2: Registra locação e status
    MitroVehicle--&gt;&gt;Cliente: Confirma locação
</code></pre>
<hr>
<h2>🧩 Comunicação entre APIs</h2>
<ul>
<li>
<p><strong>Protocolo:</strong> HTTP/REST</p>
</li>
<li>
<p><strong>Formato:</strong> JSON</p>
</li>
<li>
<p><strong>Autenticação:</strong> JWT Token (compartilhado via Identity Provider futuro)</p>
</li>
<li>
<p><strong>Política de Resiliência:</strong> Retry Policy com <code inline="">HttpClientFactory</code></p>
</li>
</ul>
<hr>

</code></pre>
<hr>
<h2>🧠 Tecnologias Utilizadas</h2>

Tecnologia | Descrição
-- | --
.NET 6 / Framework principal
Dapper / EF Core | Acesso a dados
SQL Server | Banco de dados
AutoMapper | Mapeamento de entidades
MediatR (CQRS) | Separação de comandos e queries
Swagger | Documentação das APIs
Docker | Containerização
Azure / GitHub Actions | CI/CD


<hr>
<h2>🧾 Fluxo de Deploy</h2>
<ol>
<li>
<p><strong>Commit</strong> em branch <code inline="">feature/...</code></p>
</li>
<li>
<p><strong>Pull Request</strong> para <code inline="">main</code></p>
</li>
<li>
<p><strong>Build</strong> via GitHub Actions</p>
</li>
<li>
<p><strong>Deploy</strong> em container Kubernetes</p>
</li>
</ol>
<hr>
<h2>🧭 Segurança com JWT</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Autenticação unificada (JWT entre APIs).</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Cache de veículos via Redis que reduz chamadas ao BusinessInfo.</p>
</li>
<li class="task-list-item">
</li>
</ul>
<hr></body></html><!--EndFragment-->
</body>
</html>