Política de nome de usuário do GitHub - Documentos do GitHub(function(){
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
4. Política de nome de usuário do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Política de nome de usuário do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/other-site-policies/github-username-policy)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

Neste artigo
----------

* [E se o nome de usuário que eu quero já estiver em uso?](#what-if-the-username-i-want-is-already-taken)

* [Política de marca registrada](#trademark-policy)

* [Política de apropriação de nomes](#name-squatting-policy)

Os nomes de conta do GitHub estão disponíveis por ordem de chegada e destinam-se ao uso imediato e ativo.

[E se o nome de usuário que eu quero já estiver em uso?](#what-if-the-username-i-want-is-already-taken)
----------

Lembre-se de que nem todas as atividades no GitHub são visíveis publicamente; contas sem atividade visível podem estar em uso ativo.

Não aceitamos solicitações para liberar, transferir ou recuperar nomes de usuário com base no fato de que parecem inativos ou não utilizados. Se o nome de usuário que você deseja já foi reivindicado, você precisará selecionar um nome disponível diferente, a menos que esteja apresentando uma reclamação de marca registrada, conforme descrito abaixo.

Se o nome de usuário que você deseja já foi reivindicado, considere outros nomes ou variações exclusivas. Usar um número, um hífen ou uma grafia alternativa pode ajudar você a identificar um nome de usuário desejado que ainda está disponível.

[Política de marca registrada](#trademark-policy)
----------

Se você acredita que a conta de alguém está violando seus direitos de marca registrada, encontre mais informações sobre como fazer uma reclamação de marca registrada em nossa página [Política de marca registrada do GitHub](/pt/site-policy/content-removal-policies/github-trademark-policy). Reclamações válidas relacionadas a marcas registradas são os únicos pedidos que analisamos para possível liberação de um nome de usuário já reivindicado.

[Política de apropriação de nomes](#name-squatting-policy)
----------

O GitHub proíbe o squatting de nomes de contas e os nomes de contas não podem ser reservados ou mantidos inativos para uso futuro. As contas que violam esta política de usurpação de nomes podem ser removidas ou renomeadas sem aviso prévio. Tentativas de vender, comprar ou solicitar outras formas de pagamento em troca de nomes de contas são proibidas e podem resultar na suspensão permanente da conta.
