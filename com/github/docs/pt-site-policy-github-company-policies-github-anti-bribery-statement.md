Declaração antissuborno do GitHub - Documentos do GitHub(function(){
var MODES=["auto","light","dark"],THEMES=["light","dark","dark\_dimmed","dark\_high\_contrast"],D={"colorMode":"auto","lightTheme":"light","darkTheme":"dark"};
var css=D;
try{
var m=document.cookie.match(new RegExp('(?:^|; )'+"color\_mode"+'=([^;]\*)'));
if(m){
var p=JSON.parse(decodeURIComponent(m[1]));
var fMode=function(x){return MODES.indexOf(x)\>-1?x:null;};
var fTheme=function(t){if(!t)return null;if(THEMES.indexOf(t.name)\>-1)return t.name;if(THEMES.indexOf(t.color\_mode)\>-1)return t.color\_mode;return null;};
css={colorMode:fMode(p.color\_mode)||D.colorMode,lightTheme:fTheme(p.light\_theme)||D.lightTheme,darkTheme:fTheme(p.dark\_theme)||D.darkTheme};
}
}catch(e){}
try{
var h=document.documentElement;
var q=window.matchMedia?window.matchMedia('(prefers-color-scheme: dark)'):null;
var apply=function(){
var night=css.colorMode==='auto'?!!(q&&q.matches):css.colorMode==='dark';
var theme=night?css.darkTheme:css.lightTheme;
var mode=theme.indexOf('dark')===0?'dark':'light';
h.setAttribute('data-color-mode',mode);
h.setAttribute('data-'+mode+'-theme',theme);
};
h.setAttribute('data-color-mode-preference',css.colorMode);
h.setAttribute('data-light-theme',css.lightTheme);
h.setAttribute('data-dark-theme',css.darkTheme);
apply();
if(css.colorMode==='auto'&&q){
if(q.addEventListener)q.addEventListener('change',apply);
else if(q.addListener)q.addListener(apply);
}
}catch(e){}
})();

[Skip to main content](#main-content)

[Skip to content](#main-content)

Barra lateral do recolhimento

Expandir barra lateral

1. [Página Inicial](/pt)
2. [Política do site](/pt/site-policy)
3. [Políticas da empresa do GitHub](/pt/site-policy/github-company-policies)
4. Declaração antissuborno do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Declaração antissuborno do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-company-policies/github-anti-bribery-statement)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-company-policies%2Fgithub-anti-bribery-statement.md)

Neste artigo
----------

* [Políticas do GitHub que proíbem suborno](#github-policies-prohibiting-bribery)

* [Treinamento para nossos colaboradores](#training-for-our-employees)

* [Engajando nossos parceiros](#engaging-our-partners)

O GitHub mantém nosso compromisso com práticas comerciais éticas, inclusive proibindo suborno e corrupção. Como a [Transparência Internacional](https://www.transparency.org/what-is-corruption) explica, os custos da corrupção são

* **políticos**, colocando um grande obstáculo à democracia e ao estado de direito
* **econômicos**, esgotando a riqueza nacional
* **sociais**, minando a confiança das pessoas na sociedade política, nas instituições e nos líderes
* **ambientais**, facilitando a não imposição de leis e regulamentos ambientais.

[Políticas do GitHub que proíbem suborno](#github-policies-prohibiting-bribery)
----------

O GitHub deixa claro nosso compromisso antissuborno em várias políticas da empresa. Como parte da família Microsoft, o GitHub também está comprometido com a Política Anticorrupção da Microsoft, que se aplica a todos os funcionários e contratados do GitHub, além das políticas descritas aqui.

O **Código de Ética** do GitHub proíbe que funcionários e prestadores de serviços se envolvam ou contribuam para suborno ou corrupção e estabelece requisitos de manutenção de registros:

>
>
> Você nunca deve pagar, oferecer para pagar, prometer pagar, induzir, aceitar ou autorizar o pagamento de qualquer outra coisa de valor, a qualquer pessoa—incluindo qualquer pessoa em posição de poder ou autoridade, como funcionários do governo ou em transações comerciais— para obter ou manter negócios ou garantir qualquer outra vantagem imprópria para o GitHub ou a Microsoft. Você também não deve solicitar ou aceitar suborno, propina ou qualquer outro pagamento indevido em dinheiro. ... [Funcionários do GitHub] são obrigados a manter registros precisos e justos de todas as transações envolvendo qualquer despesa feita em nome do GitHub, por exemplo, mantendo recibos e fornecendo descrições precisas de suas despesas ou qualquer outra transação envolvendo o descarte ou a transferência de ativos do GitHub. Tais ações são exigidas pela Lei de Práticas de Corrupção no Exterior dos EUA, o Reino Unido Bribery Act de 2010 e leis antissuborno de outras jurisdições nas quais o GitHub faz negócios e também são simplesmente a coisa certa a fazer.
>
>

O Código de Ética do GitHub detalha determinadas situações, incluindo presentes, viagens e entretenimento; facilitação de pagamentos; doações de caridade; empregos; e trabalhar com representantes, bem como sobre quem é considerado um funcionário do governo.

Os Padrões de Conduta do GitHub proíbem:

>
>
> Subornar funcionários do governo ou outros indivíduos para obter uma vantagem injusta e aceitar subornos de qualquer pessoa.
>
>

A **Política de Presentes e Entretenimento** do GitHub explica que o suborno não é permitido em relação a viagens ou entretenimento e fornece exemplos para ilustrar a conduta imprópria. A política descreve presentes apropriados e impróprios, viagens e despesas de entretenimento; processos da empresa para doação de presentes por diretores, executivos, funcionários e agentes do GitHub e requisitos para manutenção de registros, penalidades; e comunicação de violações. Inclui limites monetários claros para presentes juntamente com limitações anuais, com exceções limitadas para presentes aprovados pela administração apropriada. A política é clara e facilmente acessível aos funcionários e contratados do GitHub.

[Treinamento para nossos colaboradores](#training-for-our-employees)
----------

Os funcionários do GitHub são obrigados a participar de treinamento sobre corrupção, incluindo suborno. Também fornecemos treinamento adicional para pessoas e equipes particularmente relevantes, como nossa equipe de vendas. O treinamento explica elementos relevantes da Lei de Práticas de Corrupção no Exterior dos EUA e do Reino Unido Lei de Suborno de 2010. Por exemplo:

* Definição e efeitos estruturais da corrupção
* Quem está coberto, incluindo
  * Funcionários públicos ou outros em posição de poder
  * terceiros

* Que tipo de atividade é coberta, incluindo
  * Dinheiro, presentes, viagens e entretenimento
  * Pagamentos de facilitação
  * Contribuições de caridade e patrocínio

* Para que finalidade, incluindo
  * intenção
  * Vantagem ou influência imprópria

* Due diligence e bandeiras vermelhas
* Requisitos de registro

Além disso, o treinamento abrange as políticas internas do GitHub relacionadas a anticorrupção e suborno, incluindo nossa política de não retaliação (denunciante).

Enquanto a FCPA dos EUA está focada em interações com funcionários do governo, o Reino Unido A Lei do Suborno é mais ampla e se estende ao suborno de qualquer pessoa, independentemente de ser um funcionário do governo. Ambas as leis podem se estender às ações do GitHub em outras partes do mundo. As políticas do GitHub proíbem subornar qualquer pessoa, em qualquer lugar do mundo.

[Engajando nossos parceiros](#engaging-our-partners)
----------

* Os **contratos de revenda padrão do GitHub com Parceiros de Canal** incluem cláusulas anticorrupção obrigatórias. No futuro, o GitHub agora exige que nossos parceiros de canal se comprometam a cumprir esta Declaração Anticorrupção.
* A partir de agora, os **contratos com fornecedores** do GitHub exigem o compromisso de cumprir o Código de Conduta do Fornecedor da Microsoft ou esta Política Anticorrupção.
