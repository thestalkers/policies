Compromisso de Cooperação GitHub GPL - Documentos do GitHub(function(){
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
4. Compromisso de Cooperação GitHub GPL

[Site policy](/pt/site-policy)
----------

Compromisso de Cooperação GitHub GPL
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-company-policies/github-gpl-cooperation-commitment)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gpl-cooperation-commitment.md)

Esse compromisso se refere às contribuições do GitHub para o Git, o kernel do Linux e outros programas sob licenças cobertas (role até o final para ver as definições).

Nós nos baseamos em nossa declaração no [modelo](https://github.com/gplcc/gplcc/blob/master/Company/GPL%20Cooperation%20Commitment-Company-Template.md) para empresas. Consulte o [Site do Compromisso de Cooperação GPL](https://gplcc.github.io/gplcc/) para saber como outras empresas, pessoas físicas e projetos podem adotar esse compromisso.

[Nosso compromisso](#our-commitment)
----------

Antes de arquivar ou continuar a processar qualquer processo legal ou reclamação (que não seja uma Ação Defensiva) decorrente da rescisão de uma Licença Coberta, o GitHub se compromete a estender à pessoa ou entidade ("você") acusada de violar a Licença Coberta as seguintes disposições sobre cura e restabelecimento, retirado da GPL versão 3. Conforme usado aqui, o termo 'esta Licença' refere-se à Licença Coberta específica que está sendo aplicada.

No entanto, se você cessar todas as violações desta Licença, sua licença de um detentor de direitos autorais específico será restabelecida (a) provisoriamente, a menos e até que o detentor dos direitos autorais rescinda explícita e definitivamente sua licença, e (b) permanentemente, se o detentor dos direitos autorais falhar para notificá-lo da violação por algum meio razoável antes de 60 dias após a cessação.

Além disso, sua licença de um detentor de direitos autorais em particular é restabelecida permanentemente se o detentor de direitos autorais notificar você sobre a violação por algum meio razoável, esta é a primeira vez que você recebe um aviso de violação desta Licença (para qualquer trabalho) desse detentor de direitos autorais, e você corrige a violação antes de 30 dias após o recebimento da notificação.

O GitHub pretende que este Compromisso seja irrevogável, vinculativo e exequível contra o GitHub e cessionários ou sucessores dos direitos autorais do GitHub.

O GitHub pode modificar este Compromisso publicando uma nova edição nesta página ou em um local sucessor.

Definições

'Licença Coberta' significa a GNU General Public License, versão 2 (GPLv2), a GNU Lesser General Public License, versão 2.1 (LGPLv2.1), ou a GNU Library General Public License, versão 2 (LGPLv2), todas publicadas por a Fundação do Software Livre.

'Ação defensiva' significa um processo legal ou reclamação que o GitHub traz contra você em resposta a um processo ou reclamação anterior iniciado por você ou seu afiliado.

'GitHub' significa GitHub, Inc. e suas subsidiárias.

Este trabalho está disponível sob uma licença Creative Commons Attribution-ShareAlike 4.0 International.
