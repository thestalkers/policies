Termos do evento do GitHub - Documentos do GitHub(function(){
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
3. [Termos do GitHub](/pt/site-policy/github-terms)
4. Termos do evento do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Termos do evento do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-event-terms)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

Neste artigo
----------

* [1. Requisitos básicos para participar – incluindo o Código de Conduta do Evento](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. Imagens e vídeos](#2-pictures-and-videos)

* [3. Compartilhamento de informações](#3-information-sharing)

* [4. Risco, responsabilidade e indenização](#4-risk-liability-and-indemnity)

* [5. Rescisão](#5-termination)

* [6. Direito aplicável e foro](#6-choice-of-law-and-venue)

* [7. Termos gerais](#7-miscellaneous-terms)

Ao confirmar a participação em um evento do GitHub, incluindo qualquer um dos eventos ou atividades organizadas pelo GitHub em associação com o evento do GitHub (coletivamente o "Evento"), você declara que leu, entendeu e concorda com os seguintes Termos do Evento do GitHub (doravante denominado "Termos do Evento").

[1. Requisitos básicos para participar – incluindo o Código de Conduta do Evento](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

Para participar do Evento, você declara que

* Você tem a capacidade de requisitos e a autoridade necessárias para ingressar nestes Termos do Evento;
* Você leu e entendeu estes Termos do Evento e o [AUTOTITLE;](/pt/site-policy/github-terms/github-terms-of-service)
* Você concorda em cumprir o [Código de Conduta do Evento](/pt/site-policy/github-terms/github-event-code-of-conduct); e
* Se bebida alcoólica estiver sendo servida no Evento, você tem pelo menos 21 anos de idade ou está acima da idade legal para beber no local onde o Evento está sendo realizado.

Se for solicitado a interromper o comportamento considerado de assédio ou proibido, você deverá obedecer imediatamente. Se você violar o [Código de Conduta do Evento](/pt/site-policy/github-terms/github-event-code-of-conduct) ou estes Termos do Evento, os organizadores do evento poderão tomar as medidas que julgarem apropriadas, incluindo avisos ou expulsão do evento sem reembolso. Você deverá sempre obedecer às instruções dos organizadores do Evento.

[2. Imagens e vídeos](#2-pictures-and-videos)
----------

O GitHub ou seus parceiros, operadores ou prestadores de serviço às vezes tiram fotos e fazem vídeos em eventos do GitHub. Ao participar do Evento, você concorda que pode aparecer em algumas dessas fotos e vídeos e autoriza o uso deles pelo GitHub durante e após o Evento.

Além disso, se você tirar fotos ou vídeos do Evento e fornecer ao GitHub, você nos autoriza a usá-las da mesma forma e declara que as pessoas que aparecem em suas fotos e vídeos também consentiram em tal uso.

[3. Compartilhamento de informações](#3-information-sharing)
----------

Os patrocinadores do Evento, expositores e outros terceiros podem solicitar diretamente suas informações pessoais ou outras em seus estandes de exibição, eventos auxiliares ou apresentações. O fornecimento de qualquer informação a eles é voluntário e opcional, e você deve revisar as políticas de privacidade deles para determinar como eles processarão as suas informações pessoais e se você está confortável com isso.

Se, durante o evento, você fornecer suas informações a um patrocinador, expositor ou terceiro para, dentre outros, (1) Confirmar presença ou participar de uma sessão ou programa de um terceiro que não seja o GitHub, (2) apresentar seu crachá para digitalização em um estande de expositor ou sessão de debate, (3) solicitar que um patrocinador entre em contato com você por meio de sua página virtual no githubuniverse.com ou (4) participar de um sorteio ou evento promocional realizado por terceiros que não sejam o GitHub, você entende e concorda que suas informações irão para uma entidade que não é o GitHub e o GitHub não se responsabiliza pela forma como essa empresa usará ou processará as suas informações pessoais. Você deve revisar as políticas de privacidade deles para determinar como eles processarão as suas informações pessoais e se você está confortável com isso.

Os patrocinadores e expositores do evento são obrigados a cumprir os requisitos de privacidade do GitHub e todas as leis aplicáveis, incluindo a proteção de Dados Pessoais contra uso, acesso ou divulgação não autorizados.

[4. Risco, responsabilidade e indenização](#4-risk-liability-and-indemnity)
----------

### [Pressuposição de risco](#assumption-of-risk) ###

Apesar de tentarmos criar um ambiente seguro no Evento, não podemos garantir 100% de segurança para os participantes. Solicitamos que você faça a sua parte para ajudar a reduzir sua chance de se machucar no Evento.

Você concorda em considerar cuidadosamente os riscos inerentes a quaisquer atividades das quais escolha participar e tomar precauções razoáveis antes de optar por participar de um Evento. Você é responsável por suas próprias ações e quaisquer consequências resultantes. Você concorda em assumir a responsabilidade por suas ações e sua participação na máxima extensão permitida por lei. O GitHub não é responsável por quaisquer ferimentos ou acidentes que você possa sofrer no Evento.

### [Isenção de responsabilidade](#release-of-liability) ###

Você (para você, seus herdeiros, representantes pessoais ou cessionários, e qualquer outra pessoa que possa fazer uma reclamação em seu nome) libera, renuncia, exonera e concorda em não processar o GitHub e suas respectivas empresas controladoras, subsidiárias, afiliadas, executivos, diretores, parceiros, acionistas, membros, agentes, funcionários, fornecedores, patrocinadores e voluntários de todas e quaisquer reivindicações, demandas, causas de ação, danos, perdas ou despesas (incluindo custas judiciais e honorários advocatícios razoáveis) que possam surgir de, resultem ou se relacionem de alguma forma com sua participação no Evento. Essa isenção não se aplicará se o GitHub for grosseiramente negligente ou se envolver em dolo.

### [Indenização](#indemnity) ###

Você concorda em indenizar e isentar o GitHub, suas matrizes, subsidiárias, afiliadas, executivos, diretores, funcionários, agentes e representantes, incluindo custos, responsabilidades e honorários advocatícios, de qualquer reclamação ou demanda feita por qualquer terceiro devido a, relacionado ou relacionado à sua participação ou conduta no Evento.

[5. Rescisão](#5-termination)
----------

O GitHub se reserva o direito de revogar sua permissão para participar do Evento ou de proibir ou limitar sua participação no Evento por qualquer ou nenhum motivo, sem aviso prévio ou responsabilidade de qualquer tipo. A totalidade da Seção 4 destes Termos do Evento continuará válida se a sua participação no Evento for encerrada.

[6. Direito aplicável e foro](#6-choice-of-law-and-venue)
----------

A lei da Califórnia regerá estes Termos do Evento, bem como qualquer reclamação, causa de ação ou disputa que possa surgir entre você e o GitHub (uma "Reivindicação"), sem considerar conflitos de disposições legais. PARA QUALQUER REIVINDICAÇÃO APRESENTADA POR QUALQUER PARTE, VOCÊ CONCORDA EM ENVIAR E CONSENTIR À JURISDIÇÃO PESSOAL E EXCLUSIVA E FORO EXCLUSIVO DOS TRIBUNAIS ESTADUAL E FEDERAL LOCALIZADOS NO CONDADO DE SÃO FRANCISCO, CALIFÓRNIA.

[7. Termos gerais](#7-miscellaneous-terms)
----------

Você concorda que não se apresentará como funcionário, representante ou agente do GitHub (a menos, é claro, que você seja realmente empregado do GitHub).

Reservamo-nos o direito de cancelar o Evento ou qualquer evento relacionado a qualquer momento, por qualquer motivo e sem responsabilidade ou prejuízo.

O não exercício ou aplicação pelo GitHub de qualquer direito ou cláusula destes termos não constituirá renúncia desse direito ou cláusula. Se qualquer disposição destes termos for considerada inexequível ou inválida, essa disposição será limitada ou eliminada na extensão mínima necessária para que os Termos do Evento permaneçam em pleno vigor e efeito e exequíveis.

As opiniões expressas por qualquer participante do evento, palestrante, expositor ou patrocinador não são necessariamente as do GitHub. Todos os participantes, palestrantes, expositores e patrocinadores são os únicos responsáveis pelo conteúdo de todas as apresentações e qualquer outro material utilizado no Evento.

O GitHub reserva-se o direito de atualizar estes Termos do Evento a seu exclusivo critério e sem aviso prévio. Estes Termos do Evento se aplicam a todos os participantes do evento (participantes, palestrantes, patrocinadores, expositores, funcionários e equipe). Você é aconselhado a revisar estes Termos do Evento periodicamente.

Estes Termos do Evento foram atualizados pela última vez em 7 de fevereiro de 2024.
