<html><head></head><body><h1>📚 Wiki – <code inline="">core-libs</code></h1>
<p>O monorepo <code inline="">core-libs</code> contém bibliotecas reutilizáveis da Splitwave que padronizam entidades, enums, serviços, e integração com mensageria, contextos e mais.</p>
<hr>
<h2>📆 Pacotes Disponíveis</h2>

Pacote | Descrição
-- | --
@splitwave-br/core | Entidades, enums, exceptions e VO base
@splitwave-br/queue | Lógica de filas com RMQ, processors e serviço de queue
@splitwave-br/context-service | Provedor de contexto da requisição HTTP
@splitwave-br/events | Eventos de domínio para integração entre serviços
@splitwave-br/health | Healthcheck customizado
@splitwave-br/acquirers | Conectores e integrações com adquirentes externos


<hr>
<h2>📊 Estrutura do Projeto</h2>
<pre><code class="language-bash">core-libs/
├── packages/
│   ├── core/
│   ├── queue/
│   ├── context-service/
│   ├── events/
│   ├── health/
│   └── acquirers/
├── .changeset/
├── .github/
├── tsconfig.base.json
├── package.json
└── README.md
</code></pre>
<hr>
<h2>🛠️ Tecnologias</h2>
<ul>
<li>
<p>Node.js (v18+)</p>
</li>
<li>
<p>TypeScript</p>
</li>
<li>
<p>NestJS</p>
</li>
<li>
<p>RabbitMQ (via amqplib)</p>
</li>
<li>
<p>Changesets</p>
</li>
<li>
<p>GitHub Actions + GitHub Packages</p>
</li>
</ul>
<hr>
<h2>🚀 Desenvolvimento</h2>
<h3>Instalar dependências</h3>
<pre><code class="language-bash">npm install
</code></pre>
<h3>Build de todos os pacotes</h3>
<pre><code class="language-bash">npm run build:all
</code></pre>
<h3>Limpar diretórios de build</h3>
<pre><code class="language-bash">npm run clean:all
</code></pre>
<h3>Gerar <code inline="">index.ts</code> com exports automáticos (barrel)</h3>
<pre><code class="language-bash">npm run barrel
</code></pre>
<hr>
<h2>🔁 Versionamento com Changesets</h2>
<h3>Criar um changeset</h3>
<pre><code class="language-bash">npx changeset
</code></pre>
<h3>Aplicar mudanças de versão</h3>
<pre><code class="language-bash">npm run version-packages
</code></pre>
<h3>Publicar pacotes modificados</h3>
<pre><code class="language-bash">npm run publish:all
</code></pre>
<hr>
<h2>📦 Publicação</h2>
<h3>Configuração do <code inline="">.npmrc</code></h3>
<pre><code class="language-ini">@splitwave-br:registry=https://npm.pkg.github.com/
//npm.pkg.github.com/:_authToken=${NPM_TOKEN}
</code></pre>
<p>No GitHub Actions:</p>
<ul>
<li>
<p>Acesse: <code inline="">Settings &gt; Secrets and Variables &gt; Actions</code></p>
</li>
<li>
<p>Adicione um segredo chamado <code inline="">NPM_TOKEN</code></p>
</li>
</ul>
<hr>
<h2>💪 Desenvolvimento Híbrido (Project References + GitHub Packages)</h2>
<p>Este repositório suporta dois modos de consumo:</p>
<h3>Localmente:</h3>
<ul>
<li>
<p>Os pacotes são consumidos via <em>project references</em></p>
</li>
<li>
<p>Usar <code inline="">tsc -b</code> para compilar os módulos em cadeia</p>
</li>
<li>
<p>Importa direto do caminho, ex: <code inline="">@splitwave-br/core</code></p>
</li>
</ul>
<h3>Em CI/CD ou repositórios externos:</h3>
<ul>
<li>
<p>Os pacotes são instalados do GitHub Packages</p>
</li>
<li>
<p>Use <code inline="">npm install @splitwave-br/core</code> normalmente</p>
</li>
</ul>
<blockquote>
<p>⚠️ Não misture os dois modos no mesmo ambiente.</p>
</blockquote>
<hr>
<h2>🚪 Checklist de Nova Lib</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Criou pasta dentro de <code inline="">packages/</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Criou <code inline="">package.json</code>, <code inline="">tsconfig.json</code> e <code inline="">tsconfig.lib.json</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Adicionou build e exports no <code inline="">index.ts</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Rodou <code inline="">npm run build --workspace=...</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Publicou com token correto</p>
</li>
</ul>
<hr>
<h2>📃 Soluções para Erros Comuns</h2>
<h3>Erro: <code inline="">TS6307</code> / <code inline="">TS6059</code></h3>
<p>Arquivo importado está fora do <code inline="">rootDir</code> ou não listado no <code inline="">include</code>.
<strong>Solução:</strong> Certifique-se de usar:</p>
<pre><code class="language-json">"references": [
  { "path": "../core" },
  { "path": "../context-service" }
]
</code></pre>
<p>E o <code inline="">tsconfig.base.json</code> com:</p>
<pre><code class="language-json">"compilerOptions": {
  "baseUrl": ".",
  "paths": {
    "@splitwave-br/core": ["packages/core/src"],
    "@splitwave-br/context-service": ["packages/context-service/src"]
  }
}
</code></pre>
<h3>Erro: <code inline="">E401 Unauthorized</code></h3>
<p><strong>Solução:</strong> Token não configurado corretamente. Use:</p>
<pre><code class="language-bash">export NPM_TOKEN=ghp_seutokenaqui
</code></pre>
<h3>Erro: <code inline="">E409 Cannot publish over existing version</code></h3>
<p><strong>Solução:</strong> Bump a versão no <code inline="">changeset</code> e gere uma nova.</p>
<hr>
<h2>📐 Licença</h2>
<p>Privado — uso exclusivo Splitwave. Todos os direitos reservados.</p></body></html>