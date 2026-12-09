GitHub Doxxing e invasão de privacidade - Documentos do GitHub(function(){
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
3. [Políticas de Uso Aceitável](/pt/site-policy/acceptable-use-policies)
4. Vazamento e invasão de privacidade

[Site policy](/pt/site-policy)
----------

GitHub Doxxing e invasão de privacidade
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Facceptable-use-policies%2Fgithub-doxxing-and-invasion-of-privacy.md)

Não publique informações pessoais de outras pessoas. Isso inclui:

* Endereços de e-mail pessoais e privados
* Telefones
* Endereços físicos ou outras informações de localização privada
* Informações da conta bancária ou números de cartão de crédito
* Números do Seguro Social/Identidade Nacional
* Senhas
* Informações do eleitor
* Informações médicas e dados biométricos pessoais
* Outras informações privadas que podem representar um risco de segurança

Podemos considerar outras informações, como fotos ou vídeos que foram feitos ou distribuídos sem o consentimento do sujeito, como uma invasão de privacidade, especialmente quando tal material representa um risco à segurança do sujeito, como no caso de intimidação ou assédio.

O GitHub levará em consideração o contexto, bem como se o conteúdo relatado está disponível publicamente em outro lugar. Observe, no entanto, que, embora o compartilhamento de conteúdo disponível publicamente possa não ser uma violação desta política, se as informações forem compartilhadas com a intenção de assediar ou incitar outro comportamento abusivo, ele poderá violar nossa proibição de [bullying e assédio](/pt/site-policy/acceptable-use-policies/github-bullying-and-harassment).

Para obter mais informações ou saber como denunciar uma violação, consulte a [Política de Remoção de Informações Privadas](/pt/site-policy/content-removal-policies/github-private-information-removal-policy) e nossas instruções para [Denunciar Abuso](/pt/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam).
