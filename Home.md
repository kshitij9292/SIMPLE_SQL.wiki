<!--StartFragment-->
<h1>WHYSQL Project Wiki</h1>
<h2>📖 Overview</h2>
<p class="ds-markdown-paragraph">WHYSQL is a lightweight SQL database management system implemented in Go. This wiki provides comprehensive documentation for users and contributors to understand, use, and contribute to the <a id="contextregion-repositorycrumb-simple_sql-link" class="AppHeader-context-item" href="https://github.com/kshitij9292/SIMPLE_SQL" data-target="context-region-crumb.linkElement" data-analytics-event="{&quot;category&quot;:&quot;SiteHeaderComponent&quot;,&quot;action&quot;:&quot;context_region_crumb&quot;,&quot;label&quot;:&quot;SIMPLE_SQL&quot;,&quot;screen_size&quot;:&quot;full&quot;}" data-view-component="true"><span class="AppHeader-context-item-label " data-target="context-region-crumb.labelElement">SIMPLE_SQL</span></a> project.</p>
<h2>🏗️ Project Structure</h2>
<p class="ds-markdown-paragraph">WHYSQL implements a complete DBMS with these core components:</p>
<ul>
<li>
<p class="ds-markdown-paragraph"><strong>SQL Parser</strong>: Tokenizes and parses SQL queries into AST nodes</p>
</li>
</ul>
<ul>
<li>
<p class="ds-markdown-paragraph"><strong>AST Nodes</strong>: Represents different SQL operations (CREATE, SELECT, INSERT, UPDATE, DELETE)</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Database Engine</strong>: Handles table operations, data storage, and query execution</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>CLI Interface</strong>: Interactive command-line interface for database interaction</p>
</li>
</ul>
<h2>💻 Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li>
<p class="ds-markdown-paragraph">Go 1.16 or higher</p>
</li>
<li>
<p class="ds-markdown-paragraph">Git</p>
</li>
</ul>
<h3>Installation Steps</h3>
<div class="md-code-block md-code-block-dark">
<div class="md-code-block-banner-wrap">
<div class="md-code-block-banner md-code-block-banner-lite">
<div class="_121d384">
<div class="d2a24f03"><span class="d813de27">bash</span></div>
</div>
</div>
</div>
</div>
<pre><span class="token comment"># Clone the repository</span>
<span class="token function">git</span> clone https://github.com/kshitij9292/<a id="contextregion-repositorycrumb-simple_sql-link" class="AppHeader-context-item" href="https://github.com/kshitij9292/SIMPLE_SQL" data-target="context-region-crumb.linkElement" data-analytics-event="{&quot;category&quot;:&quot;SiteHeaderComponent&quot;,&quot;action&quot;:&quot;context_region_crumb&quot;,&quot;label&quot;:&quot;SIMPLE_SQL&quot;,&quot;screen_size&quot;:&quot;full&quot;}" data-view-component="true"><span class="AppHeader-context-item-label " data-target="context-region-crumb.labelElement">SIMPLE_SQL</span></a>.git

<span class="token comment"># Navigate to project directory</span>
<span class="token builtin class-name">cd</span> <a id="contextregion-repositorycrumb-simple_sql-link" class="AppHeader-context-item" href="https://github.com/kshitij9292/SIMPLE_SQL" data-target="context-region-crumb.linkElement" data-analytics-event="{&quot;category&quot;:&quot;SiteHeaderComponent&quot;,&quot;action&quot;:&quot;context_region_crumb&quot;,&quot;label&quot;:&quot;SIMPLE_SQL&quot;,&quot;screen_size&quot;:&quot;full&quot;}" data-view-component="true"><span class="AppHeader-context-item-label " data-target="context-region-crumb.labelElement">SIMPLE_SQL</span></a>

<span class="token comment"># Build the project</span>
go build <span class="token parameter variable">-o</span> <a id="contextregion-repositorycrumb-simple_sql-link" class="AppHeader-context-item" href="https://github.com/kshitij9292/SIMPLE_SQL" data-target="context-region-crumb.linkElement" data-analytics-event="{&quot;category&quot;:&quot;SiteHeaderComponent&quot;,&quot;action&quot;:&quot;context_region_crumb&quot;,&quot;label&quot;:&quot;SIMPLE_SQL&quot;,&quot;screen_size&quot;:&quot;full&quot;}" data-view-component="true"><span class="AppHeader-context-item-label " data-target="context-region-crumb.labelElement">SIMPLE_SQL</span></a>

<span class="token comment"># Run the executable</span>
./<a id="contextregion-repositorycrumb-simple_sql-link" class="AppHeader-context-item" href="https://github.com/kshitij9292/SIMPLE_SQL" data-target="context-region-crumb.linkElement" data-analytics-event="{&quot;category&quot;:&quot;SiteHeaderComponent&quot;,&quot;action&quot;:&quot;context_region_crumb&quot;,&quot;label&quot;:&quot;SIMPLE_SQL&quot;,&quot;screen_size&quot;:&quot;full&quot;}" data-view-component="true"><span class="AppHeader-context-item-label " data-target="context-region-crumb.labelElement">SIMPLE_SQL</span></a></pre>
<h2>🚀 Getting Started</h2>
<h3>Basic Usage</h3>
<div class="md-code-block md-code-block-dark">
<div class="md-code-block-banner-wrap">
<div class="md-code-block-banner md-code-block-banner-lite">
<div class="_121d384">
<div class="d2a24f03"><span class="d813de27">sql</span></div>
</div>
</div>
</div>
</div>
<pre><span class="token comment">-- Create a new database</span>
<span class="token keyword">CREATE</span> <span class="token keyword">DATABASE</span> company<span class="token punctuation">;</span>

<span class="token comment">-- Use the database</span>
<span class="token keyword">USE</span> company<span class="token punctuation">;</span>

<span class="token comment">-- Create a table</span>
<span class="token keyword">CREATE</span> <span class="token keyword">TABLE</span> employees <span class="token punctuation">(</span>
    id <span class="token keyword">INT</span> <span class="token keyword">PRIMARY</span> <span class="token keyword">KEY</span> <span class="token keyword">AUTO_INCREMENT</span><span class="token punctuation">,</span>
    name <span class="token keyword">VARCHAR</span><span class="token punctuation">(</span><span class="token number">100</span><span class="token punctuation">)</span> <span class="token operator">NOT</span> <span class="token boolean">NULL</span><span class="token punctuation">,</span>
    salary <span class="token keyword">DECIMAL</span><span class="token punctuation">(</span><span class="token number">10</span><span class="token punctuation">,</span><span class="token number">2</span><span class="token punctuation">)</span><span class="token punctuation">,</span>
    hire_date <span class="token keyword">DATE</span>
<span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">-- Insert data</span>
<span class="token keyword">INSERT</span> <span class="token keyword">INTO</span> employees <span class="token keyword">VALUES</span> <span class="token punctuation">(</span><span class="token number">1</span><span class="token punctuation">,</span> <span class="token string">'John Doe'</span><span class="token punctuation">,</span> <span class="token number">50000.00</span><span class="token punctuation">,</span> <span class="token string">'2023-01-15'</span><span class="token punctuation">)</span><span class="token punctuation">;</span>

<span class="token comment">-- Query data</span>
<span class="token keyword">SELECT</span> <span class="token operator">*</span> <span class="token keyword">FROM</span> employees <span class="token keyword">WHERE</span> salary <span class="token operator">&gt;</span> <span class="token number">40000</span><span class="token punctuation">;</span></pre>
<h3>Supported SQL Syntax</h3>
<p class="ds-markdown-paragraph">WHYSQL supports a subset of SQL including:</p>
<ul>
<li>
<p class="ds-markdown-paragraph"><strong>Data Definition Language (DDL)</strong>: CREATE TABLE, DROP TABLE</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Data Manipulation Language (DML)</strong>: SELECT, INSERT, UPDATE, DELETE</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Constraints</strong>: PRIMARY KEY, NOT NULL, AUTO_INCREMENT</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Clauses</strong>: WHERE, ORDER BY, LIMIT</p>
</li>
</ul>
<h2>📊 Data Types</h2>
<p class="ds-markdown-paragraph">WHYSQL supports these data types:</p>
<div class="ds-scroll-area _1210dd7">
<div class="ds-scroll-area__gutters" style="position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 276px;">&nbsp;</div>
Data Type | Description | Example -- | -- | -- INT | Integer values | 42 VARCHAR | Variable-length strings | 'Hello' DECIMAL | Fixed-point numbers | 123.45 DATE | Date values | '2023-01-15' BOOLEAN | True/false values | TRUE</div>
<h2>🔍 Query Optimization</h2>
<p class="ds-markdown-paragraph">While WHYSQL is a lightweight implementation, consider these optimization techniques for better performance</p>
<p class="ds-markdown-paragraph">:</p>
<ol start="1">
<li>
<p class="ds-markdown-paragraph"><strong>Filter Before Joining</strong>: Apply WHERE clauses before JOIN operations</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Appropriate Indexing</strong>: Create indexes on frequently searched columns</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Efficient Data Types</strong>: Choose the most appropriate data types for your data</p>
</li>
</ol>
<h2>📝 API Reference</h2>
<h3>Core Functions</h3>
<h4><code>SQLQueryTokenizer(query string) []Token</code></h4>
<p class="ds-markdown-paragraph">Tokenizes SQL queries into recognizable tokens.</p>
<h4><code>NewSQLParser(tokens []Token) *SQLParser</code></h4>
<p class="ds-markdown-paragraph">Creates a new SQL parser instance.</p>
<h4><code>dbms.ExecuteSQL(query string) (interface{}, error)</code></h4>
<p class="ds-markdown-paragraph">Executes SQL queries and returns results.</p>
<h2>🗃️ Database File Structure</h2>
<p class="ds-markdown-paragraph">WHYSQL stores databases in the <code>./data</code> directory with this structure:</p>
<div class="md-code-block md-code-block-dark">
<div class="md-code-block-banner-wrap">
<div class="md-code-block-banner md-code-block-banner-lite">
<div class="_121d384">
<div class="d2a24f03"><span class="d813de27">text</span></div>
</div>
</div>
</div>
</div>
<pre>data/
  └── database_name/
      └── table_name.json</pre>
<p class="ds-markdown-paragraph">Each table is stored as a JSON file containing schema and data.</p>
<h2>🧩 Extending WHYSQL</h2>
<h3>Adding New SQL Features</h3>
<ol start="1">
<li>
<p class="ds-markdown-paragraph"><strong>Extend Tokenizer</strong>: Add new keywords to <code>keywords</code> map</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Create AST Node</strong>: Implement new AST node types</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Add Parser Support</strong>: Extend parser to handle new syntax</p>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Implement Execution</strong>: Add execution logic to DBMS</p>
</li>
</ol>
<h3>Example: Adding ALTER TABLE</h3>
<div class="md-code-block md-code-block-dark">
<div class="md-code-block-banner-wrap">
<div class="md-code-block-banner md-code-block-banner-lite">
<div class="_121d384">
<div class="d2a24f03"><span class="d813de27">go</span></div>
</div>
</div>
</div>
</div>
<pre><span class="token keyword">type</span> AlterTableNode <span class="token keyword">struct</span> <span class="token punctuation">{</span>
    TableName <span class="token builtin">string</span>
    Changes   <span class="token punctuation">[</span><span class="token punctuation">]</span>TableChange
<span class="token punctuation">}</span>

<span class="token keyword">func</span> <span class="token punctuation">(</span>p <span class="token operator">*</span>SQLParser<span class="token punctuation">)</span> <span class="token function">ParseAlterTable</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token operator">*</span>AlterTableNode <span class="token punctuation">{</span>
    <span class="token comment">// Implementation here</span>
<span class="token punctuation">}</span></pre>
<h2>🐛 Troubleshooting</h2>
<h3>Common Issues</h3>
<ol start="1">
<li>
<p class="ds-markdown-paragraph"><strong>"no database selected"</strong></p>
<ul>
<li>
<p class="ds-markdown-paragraph">Solution: Use <code>USE database_name;</code> before querying</p>
</li>
</ul>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>"table already exists"</strong></p>
<ul>
<li>
<p class="ds-markdown-paragraph">Solution: Choose a different table name or DROP existing table</p>
</li>
</ul>
</li>
<li>
<p class="ds-markdown-paragraph"><strong>Syntax errors</strong></p>
<ul>
<li>
<p class="ds-markdown-paragraph">Solution: Check supported SQL syntax in this wiki</p>
</li>
</ul>
</li>
</ol>
<!--EndFragment-->