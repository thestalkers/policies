Política de remoção governamental do GitHub - Documentos do GitHub(function(){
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
3. [Outras políticas do site](/pt/site-policy/other-site-policies)
4. Política de remoção governamental do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Política de remoção governamental do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/other-site-policies/github-government-takedown-policy)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

Neste artigo
----------

* [O que é isto?](#what-is-this)

* [Como enviar uma solicitação de remoção governamental](#how-to-submit-a-government-takedown-request)

* [O que acontece quando recebemos uma solicitação de remoção completa de um governo?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [Por que publicamos avisos de remoção publicamente?](#why-do-we-publicly-post-takedown-notices)

* [O que significa se postarmos um aviso em nosso repositório gov-takedowns?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [Remoções governamentais com base em violações dos Termos de Serviço do GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [Relatórios de transparência](#transparency-reporting)

[O que é isto?](#what-is-this)
----------

De tempos em tempos, o GitHub recebe solicitações de governos para remover conteúdo que foi declarado ilegal em sua jurisdição local. Embora nem sempre concordemos com essas leis, podemos precisar bloquear o conteúdo se recebermos uma solicitação completa de um funcionário do governo para que nossos usuários nessa jurisdição continuem a ter acesso ao GitHub para colaborar e criar software.

[Como enviar uma solicitação de remoção governamental](#how-to-submit-a-government-takedown-request)
----------

Se você for um funcionário do governo e desejar solicitar a remoção de conteúdo sob esta política, poderá enviar sua solicitação usando nosso [Formulário de solicitações de remoção governamental](https://support.github.com/contact/government-takedown).

Para ser considerada completa, uma solicitação deve

* Vêm de uma agência governamental oficial e relevante
* Identificar conteúdo ilegal
* Especificar a fonte da ilegalidade nessa jurisdição (lei ou ordem judicial).

[O que acontece quando recebemos uma solicitação de remoção completa de um governo?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

Quando recebemos um aviso de uma agência governamental oficial relevante que identifica conteúdo ilegal e especifica a fonte da ilegalidade,

* Notificar os usuários afetados sobre o conteúdo específico que supostamente viola a lei e que esta é uma solicitação de remoção legal
* Permitir que os usuários afetados contestem a decisão como parte dessa notificação
* Limitar o escopo geográfico da remoção quando possível e incluí-lo como parte da notificação
* postamos a solicitação oficial que levou à remoção em nosso [repositório público de remoções governamentais](https://github.com/github/gov-takedowns).

[Por que publicamos avisos de remoção publicamente?](#why-do-we-publicly-post-takedown-notices)
----------

Estamos preocupados com a censura na Internet e acreditamos que a transparência em um nível específico e contínuo é essencial para a boa governança. Ao publicar os avisos publicamente, podemos informar melhor o público sobre qual conteúdo está sendo retido do GitHub e por quê. Publicamos avisos de remoção para documentar seu potencial de relaxar a fala.

[O que significa se postarmos um aviso em nosso repositório gov-takedowns?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

Significa que recebemos o aviso na data indicada. Isso *não* significa que o conteúdo era ilegal ou estava errado. Isso *não* significa que o usuário identificado na notificação fez algo errado. Não fazemos ou implicamos qualquer julgamento sobre o mérito das reivindicações que eles fazem. Publicamos esses avisos e solicitações apenas para fins informativos.

[Remoções governamentais com base em violações dos Termos de Serviço do GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

Em alguns casos, o GitHub recebe relatórios de funcionários do governo sobre violações dos Termos de Serviço do GitHub. Processamos essas violações como processaríamos uma violação dos Termos de Serviço relatada por qualquer outra pessoa. No entanto, notificamos os usuários afetados de que a denúncia veio de um governo e, como em qualquer outro caso, damos a eles a oportunidade de recorrer.

[Relatórios de transparência](#transparency-reporting)
----------

Além de postar notificações de remoção governamental no nosso repositório `github/gov-takedowns`, informamos sobre eles em nosso relatório de transparência. Também rastreamos e informamos em nosso relatório de transparência sobre remoções governamentais com base em violações dos Termos de Serviço do GitHub.
