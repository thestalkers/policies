Contrato de desenvolvedor registrado do GitHub - Documentos do GitHub(function(){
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
4. Contrato de desenvolvedor registrado do GitHub

[Site policy](/pt/site-policy)
----------

Contrato de desenvolvedor registrado do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-registered-developer-agreement)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-registered-developer-agreement.md)

O GitHub tem a sorte de ter muitos desenvolvedores se integrando à nossa plataforma. Achamos isso incrível e queremos tornar essa experiência ainda melhor. O Programa de Desenvolvedor do GitHub (o "Programa") nos ajuda a nos conectar com você, compartilhar informações com você e apoiar seus esforços criativos melhor do que nunca. O relacionamento especial entre o GitHub e a comunidade de desenvolvedores que o Programa cria requer um conjunto especial de termos. Bem-vindo ao Contrato de Desenvolvedor Registrado ("Contrato").

Este Contrato é um contrato legal entre você ("você") e o GitHub, Inc. ("GitHub", "nós" ou "nos"). Certifique-se de ler este Contrato com atenção - ele rege sua participação no Programa, e só estamos dispostos a permitir que você participe do Programa se você aceitar todos os termos deste Contrato. Ao clicar em "Concordo" abaixo ou ao participar do Programa de qualquer forma - por exemplo, acessando informações sobre produtos ou recursos do GitHub que ainda não estão disponíveis para o público em geral - você concorda em cumprir todas as termos deste Acordo. SE VOCÊ ESTÁ CELEBRANDO ESTE CONTRATO EM NOME DE UMA EMPRESA OU OUTRA ENTIDADE LEGAL, VOCÊ DECLARA QUE TEM AUTORIDADE LEGAL PARA VINCULAR A ENTIDADE A ESTE CONTRATO, NESSE CASO "VOCÊ" SIGNIFICARÁ A ENTIDADE QUE VOCÊ REPRESENTA. SE VOCÊ NÃO TEM TAL AUTORIDADE, OU SE VOCÊ NÃO CONCORDA COM OS TERMOS E CONDIÇÕES DESTE CONTRATO, VOCÊ DEVE SELECIONAR O BOTÃO "CANCELAR" E VOCÊ NÃO PODE PARTICIPAR DO PROGRAMA. SE VOCÊ É UMA EMPRESA OU OUTRA PESSOA JURÍDICA, VOCÊ DECLARA QUE A PESSOA QUE CLICAR EM "CONCORDO" TEM AUTORIDADE PARA VINCULÁ-LO A ESTE CONTRATO.

1. **Os Termos de Uso do GitHub.com serão aplicados**

   Você precisa ter uma conta em GitHub.com para participar do Programa. Clicar em “Concordo” na parte inferior deste Contrato significa que você também concorda em estar vinculado ao GitHub.com [Termos de Serviço](/pt/site-policy/github-terms/github-terms-of-service) (os “TOS”). No caso de um conflito direto entre este Contrato e os TOS, este Contrato prevalecerá; caso contrário, ambos os acordos se aplicarão a você simultaneamente.

2. **Termos do Programa**

   Nós postamos os [Benefícios e diretrizes do programa](/pt/integrations/concepts/github-developer-program) (a “Visão Geral do Programa”). Como você pode esperar, a Visão geral do programa mudará de tempos em tempos. Essas alterações se aplicarão a você como participante do Programa, portanto, recomendamos que você revise periodicamente a Visão geral do programa para se manter informado sobre quaisquer alterações. Por vários motivos, podemos precisar alterar, suspender ou descontinuar o Programa ou alguns dos benefícios que oferecemos. Você concorda que podemos fazer essas coisas sem responsabilização para você, exceto conforme especificado na Seção 9.

3. **Licença da API**

   Desde que você permaneça em conformidade com os TOS, este Contrato e os Termos do Programa, concedemos a Você uma licença limitada, mundialmente válida, não exclusiva e intransferível durante a vigência deste Contrato para acessar e usar nossa API (conforme definido nos [TOS](/pt/site-policy/github-terms/github-terms-of-service)) exclusivamente para fins de desenvolvimento, demonstração, teste e suporte à interoperabilidade e integrações entre seus produtos e serviços e nossos produtos e serviços.

   Você promete não fazer coisas ruins com nossa API. Entre outras coisas, isso significa que você não irá – e não permitirá ou permitirá que outros – modifiquem, publiquem, vendam, arrendam, licenciem, distribuam ou sublicenciem nossa API; descompilar, desmontar, fazer engenharia reversa ou tentar derivar o código-fonte de nossa API; reproduzir, modificar ou criar trabalhos derivados de nossa API; usar nossa API para fornecer serviços de agência de serviços, hospedagem de aplicativos ou serviços de processamento a terceiros; incorporar ou combinar ou integrar nossa API com qualquer um de seus produtos ou serviços; ou usar nossa API para participar, apoiar ou permitir qualquer tipo de atividade ilegal.

   Reservamo-nos o direito de, a qualquer momento, modificar ou descontinuar, temporária ou permanentemente, seu acesso à API (ou qualquer parte dela) com ou sem aviso prévio. É de sua exclusiva responsabilidade garantir que o uso da API seja compatível com a API atual. Além dos direitos que expressamente concedemos a você neste Contrato ou nos TOS, não concedemos a você nenhum direito ou licença à nossa API ou a quaisquer outros produtos ou serviços do GitHub.

4. **Serviços de autorização de conta**

   Como parte do Programa, o GitHub pode oferecer Serviços de Autorização de Conta, como [o OAuth 2.0](/pt/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps), com o objetivo principal de criar aplicativos que possam se integrar à plataforma GitHub. Esses Serviços de Autorização de Conta não se destinam a ser usados como o único provedor de identidade para seu aplicativo ou serviço. O GitHub se reserva o direito de suspender o acesso a qualquer aplicativo usando seus Serviços de Autorização de Conta que: (i) esteja consumindo uma quantidade desproporcional de recursos em comparação com outros aplicativos (por exemplo, se seu aplicativo estiver induzindo os usuários a criar várias contas do GitHub ou "descartáveis"); (ii) violaria as [Políticas de Uso Aceitável do GitHub](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies) se o aplicativo estivesse hospedado em nossa plataforma; (iii) facilita ou incentiva qualquer atividade de spam ou inautêntica no GitHub (por exemplo, prometendo recompensas pela criação de contas); (iv) apresente a si mesmo ou sua página de login de uma maneira que sugira patrocínio, endosso ou afiliação ao GitHub; ou (v) deturpa ou obscurece o que faz (por exemplo, se um aplicativo tomar quaisquer ações, como estrelar repositórios, em nome de um usuário sem que essa ação seja explicitamente divulgada).

5. **Seus produtos, serviços e integrações**

   Seus produtos, serviços e integrações (coletivamente, seus "Produtos") são de sua responsabilidade. Isso significa que você é o único responsável pelo desenvolvimento, operação e manutenção de todos os aspectos de seus Produtos; garantir que todos os materiais usados com ou em seus Produtos sejam legais em todas as jurisdições onde seus Produtos são usados e não promovam atividades ilegais; obter quaisquer direitos ou licenças necessárias para usar e/ou distribuir qualquer software de terceiros que você use, inclua, integre ou distribua com seus Produtos; e fornecer a seus clientes usuários finais o mesmo suporte técnico de alta qualidade para seus Produtos quando eles operam em conjunto com nossa API ou qualquer outro de nossos produtos e serviços como você faz quando eles operam por conta própria.

6. **Marketing e Publicidade**

   O marketing e a divulgação de suas integrações com o GitHub são valiosos para nós dois. Queremos ter certeza de que isso aconteça da maneira certa, por isso incluímos algumas palavras aqui para ajudar a esclarecer alguns "prós" e "nãos" básicos.

   Você concorda que não fará representações, garantias, garantias ou endossos a ninguém em nome do GitHub (incluindo, entre outras coisas, quaisquer produtos ou serviços do GitHub). A menos que digamos especificamente que está tudo bem nos Termos do Programa, você promete não declarar ou sugerir que desenvolvemos, endossamos, revisamos ou aprovamos qualquer um de seus Produtos.

   Se você optar por promover ou divulgar qualquer um de nossos produtos ou serviços em conexão com seus Produtos, precisará cumprir os termos deste Contrato, os Termos do Programa, os TOS, a [política de marca](/pt/site-policy/content-removal-policies/github-trademark-policy) e quaisquer outras políticas aplicáveis do GitHub. Sujeito aos termos e condições deste Contrato e dos TOS, e durante a vigência deste Contrato, concedemos a você uma licença limitada, revogável, mundialmente válida, não exclusiva e intransferível para usar nossas marcas, marcas de serviço e logotipos (coletivamente, as “Marcas do GitHub”) de acordo com a [política de marca](/pt/site-policy/content-removal-policies/github-trademark-policy) e conforme especificado nos Termos do Programa, exclusivamente com o propósito de divulgar sua participação no Programa.

   Queremos contar ao mundo sobre você e sua participação no Programa. Para nos ajudar a fazer isso, você nos concede uma licença limitada, revogável, mundial, não exclusiva e intransferível para usar suas marcas registradas, marcas de serviço e logotipos (coletivamente, as "Marcas do Parceiro") em nossos materiais de marketing, exclusivamente para o objetivo de promover o Programa e divulgar sua participação nele.

   Exceto conforme estabelecido neste Contrato e nos TOS, nada neste Contrato será considerado para conceder a uma parte qualquer direito, título ou interesse nas Marcas da outra parte. Seja durante ou após a vigência deste Contrato, você concorda em não: (i) desafiar nem ajudar outras pessoas a contestar as Marcas do GitHub ou nosso registro ou aplicação das Marcas do GitHub; (ii) tentar adotar, usar, solicitar ou registrar qualquer marca, marca de serviço, logotipo, URL, nome de domínio da Internet ou símbolo que seja muito semelhante às Marcas do GitHub; ou (iii) fazer quaisquer declarações negativas, falsas ou depreciativas (escritas ou verbais) a terceiros sobre nós, nossos produtos ou nossos serviços.

7. **Confidencialidade; Materiais de Pré-lançamento**

   Como desenvolvedor registrado no Programa, você pode obter acesso a informações especiais não disponíveis para o resto do mundo. Devido à natureza sensível dessas informações, é importante para nós garantir que você mantenha essas informações em segredo.

   Você concorda que qualquer informação não pública que lhe fornecermos, ou que você possa ter acesso como parte do Programa, será considerada informação confidencial do GitHub (coletivamente, "Informações Confidenciais"), independentemente de estar marcada ou identificada como tal. Você concorda em usar essas Informações Confidenciais apenas para seus fins autorizados como participante do Programa (o "Finalidade") e não para qualquer outra finalidade. Você deve tomar precauções razoáveis para evitar qualquer uso não autorizado, divulgação, publicação ou disseminação de nossas Informações Confidenciais. Você se compromete a não divulgar, publicar nem disseminar quaisquer Informações Confidenciais a terceiros que não sejam seus funcionários e prestadores de serviços, e somente na medida em que: (i) eles precisem conhecer as Informações Confidenciais para a Finalidade; (ii) você os informa sobre a natureza confidencial das Informações Confidenciais; (iii) você permanece responsável pelos atos e omissões de tais funcionários e prestadores de serviços; e (iv) não proibimos nem restringimos tal divulgação.

   Você entende que a divulgação ou uso não autorizado de nossas Informações Confidenciais pode nos causar danos irreparáveis e danos significativos que podem ser difíceis de quantificar. Assim, você concorda que teremos o direito de buscar uma medida cautelar imediata para garantir que você cumpra este Contrato, além de quaisquer outros direitos e recursos que possamos ter. Se você for obrigado por lei, regulamento ou uma ordem válida de um tribunal de jurisdição competente a divulgar nossas Informações Confidenciais, você poderá fazê-lo, mas somente se nos notificar antes de fazê-lo, e fizer o possível para limitar tal divulgação e buscar tratamento confidencial e protetor de tais informações.

   As obrigações previstas nesta Seção 7 não se aplicam às informações que você possa provar: que (i) estavam disponíveis ao público antes de serem divulgadas a você; (ii) se tornaram geralmente disponíveis ao público depois que as divulgamos a você, por nenhuma ação ou omissão de sua parte ou por parte de seus funcionários ou prestadores de serviços; (iii) eram do seu conhecimento antes de divulgarmos a você; (iv) foram divulgadas a você por um terceiro, que não tinha nenhuma obrigação de confidencialidade em relação a isso; (v) você desenvolveu de forma independente sem violação de qualquer obrigação de confidencialidade para conosco ou qualquer terceiro; ou (vi) lhe demos permissão para divulgar, por escrito e assinado por um de nossos representantes autorizados.

   Se fornecermos a você qualquer software de pré-lançamento ou documentação ou materiais relacionados, que podem incluir vídeos ou outras formas de conteúdo ("Materiais de pré-lançamento"), sujeito à sua conformidade com os termos e condições deste Contrato e dos TOS, por meio deste, concedemos a você um direito e licença não exclusivos, intransferíveis e revogáveis para usar os Materiais de Pré-lançamento apenas para apoiar seus testes e/ou desenvolvimento de produtos ou serviços projetados para operar em combinação com os sistemas ou programas para os quais o Pré-lançamento liberação Os materiais são projetados. Se os Materiais de Pré-lançamento forem acompanhados por um contrato de licença separado, você concorda que o contrato de licença separado (além de quaisquer disposições mais restritivas contidas neste Contrato ou nos TOS) será aplicado. Você concorda em não descompilar, fazer engenharia reversa, desmontar ou de outra forma reduzir os Materiais de Pré-lançamento a uma forma perceptível por humanos, e promete não modificar, rede, alugar, arrendar, transmitir, vender ou emprestar os Materiais de Pré-lançamento, no todo ou em parte. Você entende que não temos obrigação de fornecer quaisquer Materiais de Pré-lançamento para você, fornecer atualizações, aprimoramentos ou correções nos Materiais de Pré-lançamento ou notificá-lo sobre alterações que fazemos em nossos produtos e serviços, agora ou no futuro.

8. **Pagamento e taxas**

   Pode haver taxas associadas à participação no Programa. Informaremos quais são essas taxas nos Termos do Programa, conforme as atualizamos periodicamente (as "Taxas do Programa"). Se você nos forneceu suas informações de pagamento antes, você concorda que podemos cobrar no mesmo cartão de crédito ou conta do PayPal como parte deste Contrato. Caso contrário, você precisará nos fornecer uma conta de pagamento válida e outras informações de suporte. Salvo disposição expressa em contrário na Seção 9, quaisquer pagamentos que você fizer a nós para o Programa não são reembolsáveis. Você nos dá permissão para, no aniversário da sua primeira data de pagamento, fazer uma cobrança automática na sua conta de pagamento a fim de cobrir todas as Taxas do Programa do ano seguinte, a menos que você rescinda este Contrato primeiro de acordo com a Seção 1. Todas as taxas são pagas em dólares americanos e excluem todos os impostos, taxas ou impostos impostos pelas autoridades fiscais (você é responsável por tudo isso, exceto impostos baseados em nossa renda).

9. **Vigência e rescisão do contrato**

   Este Contrato começa na data em que você clica em "Concordo" e continua por um período de um (1) ano. Este Contrato será renovado automaticamente por períodos sucessivos de um ano, a menos que qualquer uma das partes notifique por escrito pelo menos trinta (30) dias antes do vencimento do prazo atual que deseja rescindir, ou um de nós o rescinda mais cedo de acordo com esta Seção 9.

   Você ou o GitHub podem rescindir este Contrato por qualquer motivo, sem justa causa, mediante notificação prévia por escrito de 30 (trinta) dias ao outro. Se rescindirmos este Contrato ou interrompermos seu acesso ao Programa por qualquer motivo que não seja sua violação deste Contrato, dos Termos do Programa ou dos TOS, nós, como seu único recurso e nossa única obrigação para tal rescisão, reembolsaremos o valor rata das Taxas do Programa que você nos pagou pelo prazo atual deste Contrato. Este Contrato será rescindido imediatamente, sem a necessidade de aviso prévio, se você violar qualquer termo deste Contrato, os Termos do Programa ou os TOS.

   Os direitos e obrigações nas Seções 1, 2, 3 (segundo e terceiro parágrafos), 4, 5, 6 (segundo e último parágrafos), 7, 8 e 10 a 22 deste Contrato sobreviverão à rescisão ou expiração deste Contrato. Após a rescisão ou expiração deste Contrato, todos os direitos e licenças que concedemos a você neste Contrato deixarão de existir imediatamente, você devolverá (ou, a nosso pedido, destruirá) todas as nossas Informações Confidenciais e quaisquer cópias (incluindo cópias eletrônicas) que estão em sua posse ou controle, e você certificará por escrito que cumpriu com esses requisitos.

10. **Garantias e isenções**

   Você nos garante que: (i) tem autoridade para assinar este Contrato e cumprir suas obrigações; (ii) conduzirá negócios de maneira que reflita sempre favoravelmente nos produtos e serviços do GitHub e em nosso bom nome, fundo de comércio e reputação; (iii) não fará declarações falsas ou enganosas sobre o GitHub ou nossos produtos e serviços; (iv) não assumirá nenhuma obrigação ou responsabilidade, nem fará qualquer declaração, garantia ou endosso a ninguém em nosso nome (incluindo, sem limitação, qualquer um de nossos produtos ou serviços); e (v) não declarará nem insinuará que desenvolvemos, endossamos, revisamos ou de outra forma aprovamos qualquer um de seus Produtos.

   O PROGRAMA, A API E QUALQUER INFORMAÇÃO CONFIDENCIAL QUE DAMOS A VOCÊ (INCLUINDO, SEM LIMITAÇÃO, OS MATERIAIS DE PRÉ-LANÇAMENTO) SÃO FORNECIDOS "COMO ESTÃO" E SEM GARANTIA DE QUALQUER TIPO, EXPRESSA OU IMPLÍCITA. NÓS NOS ISENTAMOS ESPECIFICAMENTE DE TODAS E QUAISQUER GARANTIAS OU CONDIÇÕES LEGAIS DE ATENDIMENTO A PADRÕES DE COMERCIALIZAÇÃO, ADEQUAÇÃO A UMA FINALIDADE ESPECÍFICA E NÃO VIOLAÇÃO. NÃO GARANTIMOS QUE QUAISQUER SERVIÇOS OU PRODUTOS QUE DISPONIBILIZAMOS PARA VOCÊ ATENDERÃO AOS SEUS REQUISITOS OU DE SEUS USUÁRIOS FINAIS.

11. **Indenização**

   Estamos oferecendo a você muitas coisas úteis de pré-lançamento como parte do Programa, e há maneiras de você usar essas coisas de forma inadequada, o que pode nos causar danos. Com isso em mente, e como não podemos controlar as formas como você participa do Programa, você concorda que nos indenizará, defenderá e nos isentará de todas e quaisquer reivindicações que possam surgir sob ou fora de sua participação em o programa; seu uso da API, nossas Informações Confidenciais ou quaisquer outros produtos e serviços do GitHub; sua negligência ou má conduta intencional; seus Produtos ou quaisquer integrações que você desenvolva, projete, promova ou distribua usando nossa API ou qualquer Informação Confidencial; quaisquer declarações falsas que você faça em relação a nós ou nossos produtos ou serviços; ou sua violação de qualquer parte deste Contrato.

12. **Limitação de responsabilidade.**

   EM NENHUMA CIRCUNSTÂNCIA NÓS SEREMOS RESPONSÁVEIS PERANTE VOCÊ OU TERCEIROS POR QUAISQUER DANOS INDIRETOS, ESPECIAIS, INCIDENTAIS, CONSEQUENCIAIS, EXEMPLARES OU PUNITIVOS, INCLUINDO, MAS NÃO SE LIMITANDO A, DANOS POR PERDA DE DADOS, LUCROS CESSANTES OU CUSTOS DE AQUISIÇÃO DE BENS OU SERVIÇOS SUBSTITUTOS, SEJA QUALQUER CAUSADO E SOB QUALQUER TEORIA DE RESPONSABILIDADE, SEJA EM CONTRATO, ATO ILÍCITO (INCLUINDO, SEM LIMITAÇÃO, RESPONSABILIDADE DE PRODUTOS, RESPONSABILIDADE ESTRITA E NEGLIGÊNCIA), OU QUALQUER OUTRA TEORIA, E SE SABEMOS OU DEVEMOS SABER SOBRE A POSSIBILIDADE DE TAIS DANOS. EM NENHUMA CIRCUNSTÂNCIA NOSSA RESPONSABILIDADE AGREGADA PARA COM VOCÊ DECORRENTE DE OU RELACIONADA A ESTE CONTRATO POR QUALQUER CAUSA, E INDEPENDENTEMENTE DA FORMA DE AÇÃO, SEJA EM CONTRATO OU ATO ILÍCITO, EXCEDERÁ O MAIOR DE (I) VALORES QUE VOCÊ REALMENTE NOS PAGOU SOB ESTE ACORDO; OU (II) QUINHENTOS DÓLARES ($500). AS LIMITAÇÕES PRECEDENTES SERÃO APLICADAS NÃO OBSTANTE A FALHA DO PROPÓSITO ESSENCIAL DE QUALQUER RECURSO LIMITADO INDICADO NESTE CONTRATO.

13. **Controle de exportação**

   Você não tem permissão para exportar ou reexportar nenhuma de nossas Informações Confidenciais, exceto conforme autorizado pela lei dos Estados Unidos e pelas leis da jurisdição em que as Informações Confidenciais foram obtidas. Em particular, você não tem permissão para exportar ou reexportar nossas Informações Confidenciais para nenhum país sob embargo dos EUA, para qualquer pessoa na lista de Cidadãos Especialmente Designados do Departamento do Tesouro dos EUA ou para qualquer pessoa na Lista ou Entidade de Pessoas Negadas do Departamento de Comércio dos EUA Lista. Ao ingressar no Programa ou receber qualquer uma de nossas Informações Confidenciais, você declara e garante que não está localizado em nenhum desses países ou em nenhuma dessas listas.

14. **Direitos proprietários**

   Você concorda que o GitHub e seus licenciadores detêm todos os direitos, títulos e interesses sobre a API, os Materiais de Pré-lançamento e todos os outros produtos e serviços do GitHub; todas as informações e dados relativos às suas configurações e combinações; e todas as modificações e trabalhos derivados de qualquer um dos anteriores. Você concorda em não remover, alterar, cobrir ou ofuscar quaisquer avisos de direitos autorais ou outros direitos de propriedade que colocamos ou incorporamos na API, nos Materiais de Pré-lançamento ou em quaisquer outros produtos e serviços do GitHub.

15. **Usuários governamentais**

   Se você for uma entidade governamental, esta Seção se aplica a você. Algumas de nossas Informações Confidenciais podem ser consideradas "Itens Comerciais", conforme esse termo é definido em 48 CFR §2.101, que consiste em “Software de Computador Comercial” e “Documentação do Software de Computador Comercial”, posto que esses termos são usados ​​no art. 48 da CFR. §12.212 ou 48 CFR §227.7202, conforme aplicável. De acordo com o art. 48 da CFR §12.212 ou 48 CFR §227.7202-1 a 227.7202-4, conforme aplicável, o Software de Computador Comercial e a Documentação do Software de Computador Comercial estão sendo licenciados para usuários finais do Governo dos EUA (a) apenas como Itens Comerciais e (b) apenas com os direitos concedidos a todos os outros usuários finais de acordo com aos termos e condições aqui contidos. GitHub, Inc. 88 Colin P. Kelly Street, São Francisco, CA 94107.

16. **Desenvolvimento independente**

   Nada neste Contrato prejudicará nosso direito de desenvolver, adquirir, licenciar, comercializar, promover ou distribuir produtos, software ou tecnologias que possam competir com seus Produtos.

17. **Comentários**

   Estamos sempre tentando melhorar, e seus comentários nos ajudarão a fazer isso. Se você optar por nos dar feedback, sugestões ou recomendações para o Programa ou para nossos produtos ou serviços (coletivamente, "Feedback"), você reconhece e concorda que somos livres para usar esse Feedback da maneira que quisermos, sem restrições ( sujeito a quaisquer patentes ou direitos autorais aplicáveis, é claro).

18. **Prestadores de Serviços Independentes**

   As partes deste Contrato são contratantes independentes. Nenhum de nós será considerado funcionário, agente, parceiro, franqueador, franqueado ou representante legal do outro para qualquer finalidade e nenhum de nós terá qualquer direito, poder ou autoridade para criar qualquer obrigação ou responsabilidade em nome do outro.

19. **Cessão**

   Você não tem permissão para ceder ou transferir este Contrato, ou qualquer um de seus direitos sob ele, no todo ou em parte, por força de lei ou de outra forma, sem nosso consentimento prévio por escrito.

20. **Lei regente e foro**

   Este Contrato será interpretado de acordo com as leis do Estado da Califórnia, sem levar em conta os princípios de direito internacional privado. Todas as disputas decorrentes deste Contrato estarão sujeitas à jurisdição exclusiva dos tribunais estaduais e federais localizados no Condado de São Francisco, Califórnia, e cada um de nós concorda com a jurisdição pessoal nesse local.

21. **Aditamentos; renúncias; ausência de terceiro beneficiário**

   Este Contrato não pode ser alterado, exceto por escrito e assinado por ambas as partes. Qualquer renúncia das disposições deste Contrato ou dos direitos ou recursos de uma parte sob este Contrato deve ser feita por escrito para ser efetivada. Se qualquer termo, condição ou disposição deste Contrato for considerado inválido ou inexequível, os demais termos continuarão válidos e aplicáveis em toda a extensão permitida por lei. Cada um de nós concorda expressamente que não há terceiros beneficiários deste Contrato.

22. **Acordo integral**

   Este Contrato, os TOS e os Termos do Programa contêm o acordo integral das partes com relação ao assunto em questão e substituem todas as comunicações, representações, entendimentos e acordos anteriores, escritos ou verbais. Os termos ou condições de qualquer um de seus pedidos de compra, reconhecimentos ou outros documentos que você nos enviar em conexão com este Contrato serão nulos e sem efeito.
