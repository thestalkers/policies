Política de usuarios fallecidos de GitHub - Documentación de GitHub(function(){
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

Contraer barra lateral

Expandir barra lateral

1. [Inicio](/es)
2. [Política del sitio](/es/site-policy)
3. [Otras políticas del sitio](/es/site-policy/other-site-policies)
4. Política de usuarios fallecidos de GitHub

[Site policy](/es/site-policy)
----------

Política de usuarios fallecidos de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/other-site-policies/github-deceased-user-policy)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fother-site-policies%2Fgithub-deceased-user-policy.md)

En caso de que fallezca un usuario de GitHub, podemos trabajar con una persona autorizada para determinar qué sucede con el contenido de la cuenta.

Si usted es un pariente cercano, un [sucesor previamente designado](/es/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories) u otra persona autorizada (que podría incluir un colaborador o socio comercial) de un usuario fallecido y desea realizar una solicitud con respecto a su cuenta, puede ponerse en contacto con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/). En el portal, haga clic en **Ponerse en contacto con nosotros** y proporcione la siguiente información en el mensaje:

* Denominación
* Información de Contacto
* Nombre del titular de la cuenta fallecido
* Nombre de usuario de GitHub del titular de la cuenta fallecido
* Su relación con el titular de la cuenta fallecido (incluya si ha sido designado como sucesor de la cuenta en GitHub.com)
* Si se designa como sucesor de la cuenta, el nombre de usuario de su cuenta de GitHub
* Qué acción está buscando (por ejemplo, transferir repositorios públicos, cancelar la facturación a cuenta)

Una vez que hayamos recibido su solicitud, podemos realizar un seguimiento con una solicitud de información adicional, como una copia de su identificación con foto, una copia del certificado de defunción y documentación que confirme que está autorizado para actuar en relación con la cuenta del usuario fallecido, para verificar que estamos debidamente autorizados para procesar su solicitud.

Tenga en cuenta que la información que proporciona en su solicitud se recopila de acuerdo con nuestra [Declaración de Privacidad](/es/site-policy/privacy-policies/github-general-privacy-statement) y conservaremos la información solo según sea necesario para cumplir nuestras obligaciones legales y resolver litigios.
