Política de presentes e entretenimento do GitHub - Documentos do GitHub(function(){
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
4. Política de presentes e entretenimento do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Política de presentes e entretenimento do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-company-policies/github-gifts-and-entertainment-policy)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gifts-and-entertainment-policy.md)

Neste artigo
----------

* [Políticas da empresa](#company-policies)

* [Exemplos de presentes aceitáveis e inaceitáveis](#examples-of-acceptable-and-unacceptable-gifts)

* [Processo](#process)

* [Consequências](#consequences)

* [Mais informações](#more-information)

O GitHub reconhece que nossos negócios são construídos em relacionamentos positivos e transparentes. Embora as interações informais e as trocas de presentes possam fazer parte do desenvolvimento desses relacionamentos e possam até ser consideradas costumeiras em alguns países, precisamos garantir que estamos seguindo as leis antissuborno. Temos a obrigação legal de nos comportarmos de forma ética, inclusive não usando tais interações para criar uma vantagem especial ou influenciar um negócio.

[Políticas da empresa](#company-policies)
----------

Como lembrete, nosso Código de Ética declara:

>
>
> Você nunca deve pagar, oferecer para pagar, prometer pagar, induzir, aceitar ou autorizar o pagamento de qualquer outra coisa de valor, a qualquer pessoa—incluindo qualquer pessoa em posição de poder ou autoridade, como funcionários do governo ou em transações comerciais— para obter ou manter negócios ou garantir qualquer outra vantagem imprópria para o GitHub ou a Microsoft. Você também não deve solicitar ou aceitar suborno, propina ou qualquer outro pagamento indevido em dinheiro. ... [Funcionários do GitHub] são obrigados a manter registros precisos e justos de todas as transações envolvendo qualquer despesa feita em nome do GitHub, por exemplo, mantendo recibos e fornecendo descrições precisas de suas despesas ou qualquer outra transação envolvendo o descarte ou a transferência de ativos do GitHub. Tais ações são exigidas pela Lei de Práticas de Corrupção no Exterior dos EUA, o Reino Unido Bribery Act de 2010 e leis antissuborno de outras jurisdições nas quais o GitHub faz negócios e também são simplesmente a coisa certa a fazer.
>
>

O Código de Ética do GitHub detalha determinadas situações, incluindo presentes, viagens e entretenimento; facilitação de pagamentos; doações de caridade; empregos; e trabalhar com representantes, bem como sobre quem é considerado um funcionário do governo.

Nossos Padrões de Conduta proíbem:

>
>
> Subornar funcionários do governo ou outros indivíduos para obter uma vantagem injusta e aceitar subornos de qualquer pessoa.
>
>

Isso significa que não apenas dinheiro ou equivalente a dinheiro de qualquer tipo, mas nada de valor, deve ser dado a qualquer pessoa (incluindo funcionários públicos, funcionários do governo ou qualquer pessoa em posição de poder ou autoridade, bem como pessoas que não estejam em nenhum desses posições privilegiadas) para influenciá-los ou tirar de qualquer pessoa para influenciar o GitHub. Essa atividade é proibida pela Lei de Práticas de Corrupção no Exterior dos EUA e pelas leis antissuborno do Reino Unido, que regem as ações do GitHub globalmente.

[Exemplos de presentes aceitáveis e inaceitáveis](#examples-of-acceptable-and-unacceptable-gifts)
----------

Então, o que significa "de valor"? Tenha em mente que nenhum presente é aceitável para funcionários do governo (ok, talvez adesivos). Você deve sempre perguntar a eles o que suas políticas permitem e proíbem. Mas em caso de dúvida, execute-o pelo Departamento Jurídico para ter certeza. Por exemplo, muitos congressistas americanos não permitem que você os leve para jantar e pague.

Quanto a outros clientes ou potenciais clientes, certas coisas podem parecer triviais, mas têm grande valor para outra pessoa. Por exemplo, embora possa não parecer grande coisa para você contratar a filha de seu amigo como estagiária, pode ser de grande valor para eles. Mas se ela não for qualificada e você puxar as cordas para que isso aconteça, então não está tudo bem. Além disso, se a intenção for influenciar indevidamente, qualquer coisa, por menor que seja, pode ser considerada "de valor".

\_Veja algumas outras ações que não são permitidas:\_

* Passagem aérea de primeira classe para os executivos do GitHub para resumos executivos ✈️+🍾
* Passeios de vinícola 🍷
* Recomendar o filho de um amigo para ingressar em uma escola particular de prestígio 🎓
* Ingressos para a Disneylândia 👸, a Copa do Mundo 🥅, as Olimpíadas 🏅
* Um futbol ⚽️ autografado por um jogador famoso
* Uma contribuição para uma instituição de caridade

\_Aqui estão alguns exemplos que são realmente bons para clientes ou clientes em potencial:\_

* Swag
* Passagem aérea em classe econômica para escritórios do GitHub para briefings executivos ✈️
* Ingressos do tipo Bleacher para um evento esportivo ⚾️
* Um jantar com preços razoáveis na cidade 🍽
* Uma caixinha de chocolates como agradecimento no final de ano 🍫

Todos os itens acima também se aplicam a *receber* propinas. Portanto, se um fornecedor ou fornecedor em potencial lhe enviar algo "de valor", não o aceite — ou pelo menos envie-o pelo Departamento Jurídico antes de você.

[Processo](#process)
----------

Se você planeja fornecer ou aceitar um presente informal (que não seja um de nossos itens promocionais, como camisetas e brindes de adesivos), certifique-se de seguir o processo abaixo.

Tenha em mente que o valor aceitável pode variar. Por exemplo, gastar $50 no jantar pode ser considerado muito dinheiro em alguns países, mas não tanto em outros. Então, na dúvida, pergunte!

1. De um modo geral, para quaisquer despesas que excedam $150, você precisará da aprovação (cada vez) do Departamento Jurídico por escrito. E para quaisquer presentes que você receber que excedam $150, você precisará informar isso (cada vez) ao Departamento Jurídico por escrito. (O jurídico está apenas avaliando a questão do suborno. Talvez você ainda precise verificar com as Finanças por outros motivos.)

2. Ao enviar seu relatório de despesas para reembolso, por favor:

   * Indique o destinatário e a finalidade do presente nas notas; e
   * Incluir uma cópia da aprovação por e-mail

[Consequências](#consequences)
----------

O que acontece se você não seguir a política e o GitHub acabar pagando para um cliente em potencial e sua família voar de primeira classe para o Japão e participar das Olimpíadas de Tóquio? Ou se você deixar uma mala de euros para um funcionário do governo em um armário pré-estabelecido da estação de trem?

MULTAS E CADEIA. Não necessariamente apenas para o GitHub. Você pode passar alguns anos na prisão, e não importa se o cliente já enviou um pedido ao GitHub após sua viagem ao Japão ou se o funcionário do governo pegou a mala de dinheiro. Basicamente, não importa se você realmente *fez* um suborno. Apesar de Yoda, é a tentativa que conta.

[Mais informações](#more-information)
----------

Para obter mais informações e contexto sobre regras, imposição e multas, o Departamento de Justiça dos EUA [Guia de Recursos da U.S. Foreign Corrupt Practices Act](https://www.justice.gov/sites/default/files/criminal-fraud/legacy/2015/01/16/guide.pdf) é um excelente recurso.
