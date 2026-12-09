Diretrizes da comunidade do GitHub - Documentos do GitHub(function(){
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
4. Diretrizes da comunidade do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Diretrizes da comunidade do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-community-guidelines)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-community-guidelines.md)

Neste artigo
----------

* [Mantendo uma comunidade forte](#maintaining-a-strong-community)

* [E se algo ou alguém te ofender?](#what-if-something-or-someone-offends-you)

* [O que acontece se alguém violar as políticas do GitHub?](#what-happens-if-someone-violates-githubs-policies)

* [Contestação e reintegração](#appeal-and-reinstatement)

* [Noticias legais](#legal-notices)

Milhões de desenvolvedores em todo o mundo hospedam milhões de projetos – tanto de código aberto quanto fechado – no GitHub. Temos a sorte de poder desempenhar um papel em permitir a colaboração em toda a comunidade de desenvolvedores todos os dias, o que é uma responsabilidade que não tomamos de ânimo leve. Juntos, todos nós temos a empolgante oportunidade de fazer desta uma comunidade da qual podemos nos orgulhar.

Nossa base de usuários diversificada traz diferentes perspectivas, ideias e experiências, e abrange desde pessoas que criaram seu primeiro projeto "Olá, Mundo" na semana passada até os desenvolvedores de software mais conhecidos do mundo. Estamos comprometidos em tornar o GitHub um ambiente que acolhe todas as diferentes vozes e perspectivas que nossa comunidade tem a oferecer, mantendo um local seguro para os desenvolvedores fazerem seu melhor trabalho.

Ao esboçar o que pensamos ser um modelo de [comunidade segura, acolhedora e produtiva](https://opensource.guide/building-community/) como o GitHub, esperamos ajudar você a entender a melhor forma de interagir e colaborar em nossa plataforma de acordo com os [Termos de Serviço](/pt/site-policy/github-terms/github-terms-of-service) e as [Políticas de Uso Aceitável](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies).

Incentivamos os membros da nossa comunidade a comunicar as expectativas de forma clara, [moderar](#what-if-something-or-someone-offends-you) seus projetos, sempre que possível, e [denunciar](https://github.com/contact/report-abuse) qualquer conteúdo que possa violar nossas [políticas](/pt/site-policy/github-terms/github-terms-of-service). A equipe do GitHub investigará quaisquer denúncias de abuso e poderá moderar o conteúdo público em nosso site que determinarmos que viola nossos Termos de Serviço.

[Mantendo uma comunidade forte](#maintaining-a-strong-community)
----------

O objetivo principal da comunidade GitHub é colaborar em projetos de software. Estamos comprometidos em manter uma comunidade onde os usuários são livres para se expressar e desafiar as ideias uns dos outros, tanto técnicas quanto outras. Ao mesmo tempo, é importante que os usuários permaneçam respeitosos e dêem espaço para que outros contribuam abertamente. Para promover um ambiente seguro e produtivo, incentivamos os membros de nossa comunidade a observar essas diretrizes para informar como eles interagem em nossa plataforma. Abaixo, você encontrará algumas sugestões sobre como ter interações bem-sucedidas como um membro valioso da comunidade do GitHub.

* **Seja acolhedor e tenha a mente aberta** – Novos usuários se juntam à comunidade todos os dias. Alguns são desenvolvedores bem estabelecidos, enquanto outros estão apenas começando. Esteja aberto a outras ideias e níveis de experiência. Abra espaço para outras opiniões que não sejam as suas e seja receptivo aos novos colaboradores e aos que estão começando.

* **Seja respeitoso** – Trabalhar em um ambiente colaborativo significa que podem ocorrer divergências. Mas lembre-se de criticar ideias, não pessoas. Compartilhe críticas ponderadas e construtivas e seja cortês com aqueles com quem você interage. Se você não puder se envolver com respeito, considere dar um passo atrás ou usar algumas de nossas ferramentas de moderação para diminuir uma situação tensa.

* **Seja empático** – O GitHub é uma comunidade global com pessoas de uma ampla variedade de experiências e perspectivas, muitas das quais podem ser diferentes das suas. Tente se colocar no lugar dos outros e entender seus sentimentos antes de abordá-los. Faça o seu melhor para ajudar a tornar o GitHub uma comunidade onde outras pessoas se sintam seguras para fazer contribuições, participar de discussões e compartilhar ideias diferentes.

[E se algo ou alguém te ofender?](#what-if-something-or-someone-offends-you)
----------

Embora algumas divergências possam ser resolvidas com comunicação direta e respeitosa entre os membros da comunidade, entendemos que nem sempre é o caso. Incentivamos nossa comunidade a entrar em contato com o Suporte do GitHub por meio do [Portal de suporte do GitHub](https://support.github.com/) quando acreditar que o conteúdo ou a atividade que encontraram viole nossas políticas. No entanto, se você encontrar algo ou alguém no site que considere censurável, aqui estão algumas maneiras pelas quais o GitHub permite que você tome medidas:

* **Comunique as expectativas** – Os mantenedores podem definir diretrizes específicas da comunidade para ajudar os usuários a entender como interagir com seus projetos, por exemplo, no README de um repositório, [arquivo CONTRIBUTING](/pt/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors), ou [código de conduta específico](/pt/communities/setting-up-your-project-for-healthy-contributions/adding-a-code-of-conduct-to-your-project). Você pode encontrar informações adicionais sobre como construir comunidades na página [Comunidades](/pt/communities).

* **Modere os comentários** – Usuários com [privilégios de acesso para gravação](/pt/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) em um repositório podem [editar, excluir ou ocultar os comentários de qualquer pessoa](/pt/communities/moderating-comments-and-conversations/managing-disruptive-comments) em commits, solicitações de pull e problemas. Qualquer pessoa com acesso de leitura a um repositório pode visualizar o histórico de edição de um comentário. Autores de comentários e pessoas com acesso para gravação em um repositório também podem excluir informações confidenciais de um [histórico de edições de comentários](/pt/communities/moderating-comments-and-conversations/tracking-changes-in-a-comment). Moderar seus projetos pode parecer uma grande tarefa se houver muita atividade, mas você pode [adicionar colaboradores](/pt/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository#collaborator-access-for-a-repository-owned-by-a-personal-account) para ajudar você a gerenciar a comunidade.

* **Bloqueie as conversas** – Se uma discussão sobre um problema, solicitação de pull ou commit sair de controle, fugir do assunto ou violar o código de conduta do projeto ou das políticas do GitHub, proprietários, colaboradores e qualquer outra pessoa com acesso para gravação podem colocar um bloqueio temporário ou permanente na conversa. Para saber mais, confira [Bloquear conversas](/pt/communities/moderating-comments-and-conversations/locking-conversations).

* **Bloqueie os usuários** – Se você encontrar um usuário específico com o qual prefere não se envolver, poderá [bloqueá-lo de sua conta pessoal](/pt/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-personal-account) ou [da sua organização](/pt/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-organization).

* **Limite as interações** – Se o seu projeto público estiver recebendo atenção indesejada, sendo trollado, sendo enviado como spam ou de outra forma, você terá a opção de configurar [limites de interação temporária](/pt/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository) para impedir que determinados usuários interajam com o repositório. Você pode até definir [limites de revisão de código](https://github.blog/2021-11-01-github-keeps-getting-better-for-open-source-maintainers/#preventing-drive-by-pull-request-approvals-and-requested-changes) para garantir contribuições de qualidade em seus projetos.

Embora tenhamos grande interesse em capacitar os mantenedores a moderarem seus próprios projetos, entre em contato com Contate-nos por meio do portal [GitHub Support](https://support.github.com) se precisar de suporte adicional para lidar com alguma situação.

[O que acontece se alguém violar as políticas do GitHub?](#what-happens-if-someone-violates-githubs-policies)
----------

Contamos com relatórios da comunidade, bem como detecção proativa, para ajudar a garantir que o GitHub seja uma plataforma segura, acolhedora e produtiva para desenvolvedores de software. Há uma variedade de fatores que consideramos quando tomamos conhecimento de comportamento ou conteúdo que não está de acordo com as políticas do GitHub. No entanto, nossa abordagem de aplicação de políticas e moderação de conteúdo prioriza nossa visão de ser o lar de todos os desenvolvedores. Isso significa:

* Otimizamos para colaboração de código. Reconhecemos que o código pode ter vários usos e distinguimos entre como o código está sendo usado na plataforma e outros usos possíveis. Também pensamos em como nossas ações de fiscalização podem afetar uma rede potencialmente complicada de interdependências em toda a plataforma e visamos restringir o mínimo possível de conteúdo legítimo.

* Adotamos uma abordagem centrada no ser humano para a moderação de conteúdo e adaptamos nossas respostas para atender às necessidades de uma situação específica. Nossa equipe global investiga os relatórios que recebemos caso a caso - considerando o contexto e os fatos ao redor - antes de agir. Isso pode incluir a consideração de conteúdo potencialmente ofensivo sendo postado de uma forma que não tenha contexto ou facilite a visualização ou interação involuntária de outros usuários ao usar o GitHub. Nesses casos, podemos favorecer a moderação para proteger nossa comunidade.

* Nossas decisões estão enraizadas em nossa crença central de que servir uma comunidade interconectada e capacitar o progresso humano por meio da colaboração do desenvolvedor requer um compromisso com a diversidade, inclusão e pertencimento.

Nos casos em que decidimos que a ação de moderação é necessária, estas são algumas das maneiras pelas quais podemos responder:

* Removendo o conteúdo ofensivo
* Bloquear ou desativar o conteúdo ofensivo
* Fazendo downgrade da visibilidade do conteúdo ofensivo
* Ocultar uma conta de usuário ou organização da exibição pública
* Suspensão de uma conta de usuário ou organização

[Contestação e reintegração](#appeal-and-reinstatement)
----------

Se o conteúdo ou a conta foi desativado ou restrito e você busca o restabelecimento ou deseja contestar, consulte a [Página de Recurso e Reposição](/pt/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) para obter informações sobre o processo e use o [Formulário de Recurso e Restabelecimento](https://support.github.com/contact/reinstatement) para enviar uma solicitação.

[Noticias legais](#legal-notices)
----------

Dedicamos estas Diretrizes da Comunidade ao domínio público para qualquer pessoa usar, reutilizar, adaptar ou o que for, segundo os termos de [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Estas são apenas diretrizes; elas não modificam os [Termos de Serviço](/pt/site-policy/github-terms/github-terms-of-service) e não têm a pretensão de ser uma lista completa. Segundo esses termos, o GitHub mantém o livre arbítrio para remover qualquer conteúdo ou encerrar qualquer conta por atividade que viole as [Políticas de Uso Aceitável](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies). Estas diretrizes descrevem quando exerceremos essa discrição.
