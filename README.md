<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documentação do Projeto - Up Solidário</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f8f9fa;
            color: #212529;
        }
        .container {
            max-width: 960px;
            margin: 2rem auto;
            padding: 2rem;
            background-color: #ffffff;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
        }
        h1, h2, h3 {
            color: #343a40;
            border-bottom: 2px solid #0d6efd;
            padding-bottom: 0.5rem;
            margin-top: 2rem;
            margin-bottom: 1rem;
        }
        h1 {
            text-align: center;
            border-bottom: none;
            font-size: 2.5rem;
        }
        p {
            margin-bottom: 1rem;
        }
        ul {
            padding-left: 20px;
        }
        li {
            margin-bottom: 0.5rem;
        }
        blockquote {
            background-color: #e9ecef;
            border-left: 5px solid #0d6efd;
            padding: 1rem;
            margin: 1.5rem 0;
            font-style: italic;
        }
        code {
            background-color: #e9ecef;
            padding: 0.2rem 0.4rem;
            border-radius: 4px;
            font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
        }
        .section-title {
            color: #0d6efd;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Documentação do Projeto: Up Solidário</h1>

        <h2>1. Diagrama de Arquitetura do Sistema</h2>
        <p>Este diagrama mostra uma visão de alto nível de como todos os componentes do "Up Solidário" se conectam e comunicam, desde o utilizador final até aos serviços na nuvem.</p>

        <h3>Componentes Principais</h3>
        <ul>
            <li><strong>Utilizadores:</strong>
                <ul>
                    <li><strong>Doador:</strong> A pessoa que irá usar a aplicação para descobrir causas e fazer doações.</li>
                    <li><strong>ONG / Admin:</strong> Os gestores das organizações ou da plataforma, que irão usar o sistema para criar campanhas e gerir a aplicação.</li>
                </ul>
            </li>
            <li><strong>Aplicações Frontend (As Interfaces):</strong>
                <ul>
                    <li><strong>App Mobile (React Native):</strong> A aplicação para telemóvel, o principal ponto de contacto para os Doadores.</li>
                    <li><strong>Portal Web (Next.js):</strong> O site, utilizado pelas ONGs e Admins para gestão.</li>
                </ul>
            </li>
            <li><strong>Backend na Nuvem (A nossa API no Fly.io):</strong>
                <ul>
                    <li><strong>API Django REST (Python/Gunicorn):</strong> O "cérebro" da aplicação. Processa todos os pedidos, gere a lógica de negócio e interage com a base de dados e serviços externos.</li>
                    <li><strong>Base de Dados (PostgreSQL):</strong> O "armazém" permanente de toda a informação do projeto.</li>
                </ul>
            </li>
            <li><strong>Serviços Externos:</strong>
                <ul>
                    <li><strong>Stripe:</strong> O nosso parceiro para processar pagamentos de forma segura.</li>
                </ul>
            </li>
        </ul>

        <h3>Fluxo de Comunicação</h3>
        <p>Um fluxo de doação típico começa com um <strong>Doador</strong> na <strong>App Mobile</strong>. A app faz um pedido via HTTPS para a nossa <strong>API Django</strong>. A API, por sua vez, comunica com o <strong>Stripe</strong> para criar a transação e com a <strong>Base de Dados PostgreSQL</strong> para registar os dados. Após a confirmação do pagamento, o <strong>Stripe</strong> notifica a nossa API através de um Webhook, que atualiza a Base de Dados e dispara a lógica de gamificação.</p>


        <h2>2. Diagrama do Banco de Dados (Entidade-Relacionamento)</h2>
        <p>Este diagrama explica como as nossas "tabelas" de informação se relacionam umas com as outras dentro da nossa base de dados PostgreSQL.</p>
        
        <h3>Tabelas (Modelos) e Relações</h3>
        <ul>
            <li><strong>User (Utilizador):</strong> A tabela central que armazena os perfis de todos os participantes. Contém campos como <code>id</code>, <code>username</code>, e o nosso campo personalizado <code>type</code> ('DOADOR', 'ONG', 'ADMIN').</li>
            <li><strong>NGO (ONG):</strong> Armazena as informações específicas de uma organização. Possui uma relação **Um-para-Um** com a tabela <code>User</code>, garantindo que cada registo de ONG corresponda a um e apenas um registo de utilizador.</li>
            <li><strong>Campaign (Campanha):</strong> Contém os detalhes de cada campanha de arrecadação. Possui uma relação **Muitos-para-Um** com a tabela <code>NGO</code> (Uma ONG pode ter várias Campanhas).</li>
            <li><strong>Donation (Doação):</strong> Regista cada transação, conectando um doador a uma campanha. Possui duas relações **Muitos-para-Um**: uma para <code>User</code> (um utilizador pode fazer muitas doações) e outra para <code>Campaign</code> (uma campanha pode receber muitas doações).</li>
            <li><strong>Gamificação (PointEvent, Badge, UserBadge):</strong> Estas tabelas registam os pontos e as medalhas. Estão todas ligadas numa relação **Muitos-para-Um** com a tabela <code>User</code> para registar as suas recompensas.</li>
        </ul>

        <h2>3. Análise de Tecnologias-Chave</h2>
        <p>Esta secção detalha as tecnologias empregues, as métricas de sucesso, e a relação do nosso projeto com os critérios de sucesso e trabalhos existentes.</p>

        <h3>Comparação entre a Situação Anterior e a Solução Proposta</h3>
        <blockquote>
            <strong>Situação Anterior (O Problema):</strong> O ecossistema de doações atual é fragmentado e sofre de uma crise de confiança. [cite_start]Potenciais doadores hesitam em contribuir por não saberem se o seu dinheiro chegará ao destino ou qual será o seu impacto real[cite: 359].
            <br><br>
            <strong>Solução Proposta (Up Solidário):</strong> A nossa plataforma atua como uma **ponte tecnológica de confiança e engajamento**. Introduzimos um marketplace social onde a transparência é um requisito. [cite_start]A principal inovação é a **gamificação**, que transforma o ato de doar numa experiência contínua e recompensadora, com o potencial de aumentar em até 300% o volume de doações na região[cite: 367].
        </blockquote>

        <h3>Métricas Obtidas (Desempenho, Segurança, Engajamento)</h3>
        <ul>
            <li><span class="section-title">Desempenho:</span> A arquitetura com Gunicorn, Whitenoise, PostgreSQL e Paginação garante que a API tenha tempos de resposta rápidos, mesmo com grandes volumes de dados.</li>
            <li><span class="section-title">Segurança:</span> Implementámos um sistema de autenticação moderno com Tokens JWT, permissões granulares, Rate Limiting, cabeçalhos de segurança HTTP e configurações de produção seguras (`DEBUG=False`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`).</li>
            <li><span class="section-title">Engajamento:</span> A principal métrica de engajamento é o nosso sistema de gamificação. [cite_start]Através de Sinais (Signals) Django, criámos um ciclo reativo onde uma doação confirmada gera automaticamente eventos de pontos para o doador, incentivando o engajamento contínuo[cite: 322, 323, 324, 325, 326, 327].</li>
        </ul>

        <h3>Relação com os Critérios de Sucesso da Proposta</h3>
        [cite_start]<p>O projeto está diretamente alinhado com os critérios de sucesso definidos na metodologia[cite: 65, 66, 67, 68, 69]:</p>
        <ul>
            <li><strong>Fábrica de Software:</strong> Seguimos um processo ágil com entregas incrementais.</li>
            [cite_start]<li><strong>DevOps:</strong> O projeto está totalmente containerizado com Docker, versionado no GitHub e foi implantado na nuvem (Fly.io)[cite: 25, 23].</li>
            [cite_start]<li><strong>Tópicos Avançados:</strong> Utilizamos tecnologias como APIs RESTful, um sistema de pagamentos externo (Stripe), e a base para IA com um sistema de matching inteligente[cite: 319, 320, 321].</li>
            [cite_start]<li><strong>Extensão:</strong> A nossa solução atende diretamente à dor do "cliente" (a falta de confiança e transparência) com o objetivo de gerar um impacto social mensurável[cite: 35].</li>
        </ul>

        <h3>Gráficos, Tabelas ou Dashboards</h3>
        <p>A nossa plataforma foi projetada para gerar dados que podem ser visualizados em dashboards. [cite_start]A arquitetura prevê um Dashboard Administrativo de Transparência e um Dashboard de Impacto com Métricas Visuais[cite: 321]. Um exemplo de dashboard que poderia ser construído incluiria:</p>
        <ul>
            <li>Gráfico de Doações por Categoria.</li>
            <li>Mapa de Calor de Doações por Região.</li>
            <li>Funil de Engajamento de Utilizadores.</li>
            <li>Tabela de Ranking de Doadores (Leaderboard).</li>
        </ul>
        
        <h3>Relação com Trabalhos Similares Existentes</h3>
        <p>O "Up Solidário" posiciona-se de forma única no mercado de plataformas de doação. Ao contrário de plataformas de crowdfunding que focam em campanhas pontuais, o nosso foco é criar uma <strong>relação contínua</strong> entre doadores e ONGs através da gamificação e da transparência pós-campanha. Enquanto outras ferramentas focam na <strong>transação</strong>, o "Up Solidário" foca na <strong>relação</strong> e na <strong>confiança</strong>.</p>
    </div>
</body>
</html>
