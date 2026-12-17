<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v10.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v10.svg">
  <img alt="Fabrício Candido. Administration student and developer." src="assets/banner-dark-v10.svg" width="100%">
</picture>

<p align="right"><sub><a href="https://github.com/canndidojs/canndidojs/blob/main/README.md">English</a> &nbsp;·&nbsp; <b>Português</b></sub></p>

Gravataí, RS &nbsp;·&nbsp; Português &nbsp;·&nbsp; Inglês técnico &nbsp;·&nbsp; Administração + código

Estudante de **Administração** (UNIASSELVI) e desenvolvedor, em Gravataí (RS). Divido o dia entre a planilha de gestão e o código.

Gosto de software que o pessoal realmente usa. Quem usa o ERP em que trabalho senta a poucos metros de mim e avisa na hora quando algo não funciona, e é por isso que eu começo sempre perguntando como o processo é hoje, onde ele trava e quem vai usar a tela.

**Agora:** evoluindo o ERP da **Artuga Terraplenagem**, que a empresa usa todo dia, e estudando para o **AWS Certified Cloud Practitioner** (CLF-C02).

<br>

### Ferramentas

<table>
  <tr><td><b>Linguagens</b></td><td>JavaScript &nbsp;/&nbsp; TypeScript &nbsp;/&nbsp; SQL</td></tr>
  <tr><td><b>Front-end</b></td><td>React &nbsp;/&nbsp; HTML &nbsp;/&nbsp; CSS &nbsp;/&nbsp; Material UI</td></tr>
  <tr><td><b>Back-end</b></td><td>Node.js &nbsp;/&nbsp; APIs REST</td></tr>
  <tr><td><b>Cloud</b></td><td>AWS (em estudo)</td></tr>
  <tr><td><b>Ferramentas</b></td><td>Git &nbsp;/&nbsp; GitHub &nbsp;/&nbsp; VS Code</td></tr>
</table>

<br>

### ERP da Artuga

Sistema de Windows que substituiu papel, planilha e a "caixinha de notas" na rotina de uma empresa de terraplenagem. Construí a partir do processo: pergunto como o trabalho é feito hoje, onde ele trava e quem vai usar a tela, e levo o retorno de quem usa, a poucos metros de mim.

**O que ele faz**

- **Lançamentos e medição:** registra os papéis dos motoristas e operadores (romaneio, placa, cliente, serviço, horas ou m³) e gera a planilha Excel de medição no modelo da empresa, uma por cliente por mês.
- **Orçamentos:** numerados `ORC-0001`, com revisões e situação, exportados em Excel e PDF.
- **A receber:** por cliente, o que está fechado, enviado e pago; várias notas de uma vez, pagamento parcial.
- **Notas fiscais e boletos:** solte a foto de um comprovante e um OCR local (sem internet) preenche a ficha. Ele nunca decide "pago" sozinho. Boleto parcelado, importação de extrato (OFX) e fornecedores.
- **Frota:** veículos, custo de manutenção por km ou hora, aviso de troca de óleo.
- **Folha ponto:** funcionários, cálculo mensal, planilha para a contabilidade e PDF para imprimir.

**Por que ele se sustenta**

- **125 versões**, cada uma registrada no changelog, com aviso de atualização dentro do programa.
- **3 computadores ao mesmo tempo** na mesma pasta de dados: cada registro é um arquivo, a gravação é atômica (`fsync`) e há cópia de segurança automática por dia.
- **44 arquivos de teste automático** que abrem o programa de verdade, digitam pelo teclado e conferem tela, dados gravados e planilhas, inclusive texto malicioso digitado em todos os campos.

<sub>As telas abaixo usam apenas dados fictícios.</sub>

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/erp/inicio.png" alt="Tela inicial" width="100%"></td>
    <td width="50%" valign="top"><img src="assets/erp/lancamentos.png" alt="Lançamentos" width="100%"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/erp/orcamentos.png" alt="Orçamentos" width="100%"></td>
    <td width="50%" valign="top"><img src="assets/erp/a-receber.png" alt="A receber" width="100%"></td>
  </tr>
</table>

<br>

### Trabalhos selecionados

<table>
  <tr>
    <td width="50%" valign="top"><b>ERP da Artuga</b></td>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/emberbar"><b>Emberbar</b></a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><sub>Sistema de gestão usado todo dia na empresa. Detalhes acima. Código privado.</sub></td>
    <td width="50%" valign="top"><sub>Mostra os seus limites de uso do Claude direto na barra de tarefas do Windows.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><code>React</code> <code>Node.js</code> <code>SQL</code></td>
    <td width="50%" valign="top"><code>Swift</code></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/agenda-obsidian"><b>Agenda Obsidian</b></a></td>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/Cadastros"><b>Cadastros</b></a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><sub>Agenda desktop ligada ao Obsidian.</sub></td>
    <td width="50%" valign="top"><sub>Telas de cadastro com React, TypeScript e Material UI.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><code>HTML</code> <code>JavaScript</code></td>
    <td width="50%" valign="top"><code>React</code> <code>TypeScript</code> <code>Material UI</code></td>
  </tr>
</table>

<sub>Também: <a href="https://github.com/canndidojs/estudos-node">estudos de back-end com Node.js</a> · <a href="https://github.com/canndidojs/lp-colina">landing page da Colina Tech</a></sub>

<br>

<sub>Curso: <b>CodeBoost</b> (<a href="https://github.com/canndidojs/codeboost-curso">exercícios</a>)<br>Certificação: <b>AWS Certified Cloud Practitioner</b> (CLF-C02), em andamento</sub>

<br>

### Como eu trabalho

- Entendo o problema do usuário antes de escolher a tecnologia.
- Prefiro uma tela simples que o pessoal use a uma bonita que ninguém abre.
- O que aprendo em Administração sobre processo, custo e controle vira regra de negócio no código.
- Leio documentação em inglês sem tradutor.

<br>

### Números no GitHub

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=canndidojs&show_icons=true&locale=pt-br" alt="Números no GitHub" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=canndidojs&layout=compact&locale=pt-br" alt="Top languages" height="165">
</p>

<br>

### Contato

[LinkedIn](https://www.linkedin.com/in/fabricio-candido) &nbsp;·&nbsp; [E-mail](mailto:cf.pessoal13@gmail.com)
