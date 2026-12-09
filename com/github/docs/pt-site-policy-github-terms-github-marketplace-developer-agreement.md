Contrato de desenvolvedor do GitHub Marketplace - Documentos do GitHub(function(){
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
4. Contrato de desenvolvedor do GitHub Marketplace

[Site policy](/pt/site-policy)
----------

Neste artigo

Contrato de desenvolvedor do GitHub Marketplace
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-marketplace-developer-agreement)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-marketplace-developer-agreement.md)

Neste artigo
----------

* [1. DEFINIÇÕES](#1definitions)

* [2. PROPÓSITO E OUTORGA DE LICENÇA](#2purpose-and-license-grant)

* [3. RESTRIÇÕES E RESPONSABILIDADES](#3restrictions-and-responsibilities)

* [4. REMOÇÕES](#4takedowns)

* [5. DECLARAÇÕES, GARANTIAS E ACORDOS](#5representations-warranties-and-covenants)

* [6. APLICATIVOS OU PRODUTOS PAGOS](#6paid-applications-or-products)

* [7. PROPRIEDADE](#7ownership)

* [8. LIMITAÇÃO DE RESPONSABILIDADE](#8limitation-of-liability)

* [9. INDENIZAÇÃO](#9indemnification)

* [10. RESCISÃO](#10termination)

* [11. MODIFICAÇÃO](#11modification)

* [12. CESSÃO; ACORDO INTEGRAL; REVISÕES](#12assignment-entire-agreement-revisions)

* [13. INDEPENDÊNCIA DAS CLÁUSULAS](#13severability)

* [14. RELACIONAMENTO ENTRE AS PARTES](#14-relationship-of-the-parties)

* [15. NOTIFICAÇÃO](#15-notice)

* [16. LEI APLICÁVEL](#16-governing-law)

* [17. RESTRIÇÕES DE EXPORTAÇÃO](#17-export-restrictions)

* [18. DADOS DE USO](#18-usage-data)

* [19. ACESSO DE PRÉ-LANÇAMENTO](#19-pre-release-access)

**Estes termos e condições (o “Contrato”) regem sua participação no programa do GitHub Marketplace. ao se inscrever para participar do programa do marketplace ou clicar em “Aceito” abaixo, você confirma que compreende este contrato e aceita todos os termos e condições. se você está celebrando este contrato em nome de uma empresa ou outra pessoa jurídica, você declara que tem autoridade legal para vincular a entidade a este contrato; nesse caso, “Você” significará a entidade que você representa.**

Data de início de vigência: 27 de maio de 2025

[1. DEFINIÇÕES](#1definitions)
----------

Os termos em letras maiúsculas usados neste Contrato e não definidos neste documento terão o significado estabelecido nos Termos de Serviço do GitHub localizados em [https://docs.github.com/articles/github-terms-of-service](/pt/site-policy/github-terms/github-terms-of-service). Esses Termos de Serviço são referidos como "Termos" ou "TdS".

"Ação" significa um fluxo de trabalho que permite implementar lógica personalizada para executar uma tarefa específica com o GitHub sem que seja necessário criar um aplicativo.

"Características da Marca" significa as marcas registradas e a propriedade intelectual semelhante para cada parte.

"Desenvolvedor" ou "Você" significa a empresa ou indivíduo que criou o Aplicativo do Desenvolvedor.

"Aplicativo do Desenvolvedor" ou "Produto do Desenvolvedor" significa o software, conteúdo relacionado e materiais digitais criados por Você para uso em conexão com o GitHub e acessíveis via Marketplace. Isso inclui Ações, Extensões do GitHub Copilot e outros aplicativos ou produtos que usam ou interagem com a tecnologia de inteligência artificial (IA) generativa.

"Usuário Final" significa qualquer pessoa, empresa ou outra entidade legal que adquirirá licenças para um Produto do Desenvolvedor por meio do GitHub Marketplace.

"API do GitHub" significa qualquer interface de programação de aplicativos proprietária desenvolvida pelo GitHub, e inclui a API do GitHub Copilot. O acesso e o uso da API do GitHub são regidos pelos TdS.

"GitHub Marketplace" ou "Marketplace" significa o site de mercado on-line proprietário operado pelo GitHub onde os Produtos do Desenvolvedor podem ser entregues aos Usuários Finais.

"Listagem" significa o conteúdo fornecido para listar o Produto do Desenvolvedor no GitHub Marketplace.

"Impostos" significa qualquer imposto, de qualquer tipo ou espécie, independentemente da origem, incluindo juros ou multas sobre o mesmo.

"Token" significa as credenciais que o desenvolvedor deve obter para acessar uma API do GitHub.

"Dados de uso" significa dados relacionados ao Marketplace gerados em conexão com o uso do GitHub Marketplace pelo Usuário Final e licenciamento de Produtos do Desenvolvedor, incluindo, entre outros, estatísticas de uso e dados de vendas agregados. Os Dados de Uso não incluem e excluem especificamente informações bancárias e de pagamento.

[2. PROPÓSITO E OUTORGA DE LICENÇA](#2purpose-and-license-grant)
----------

**2.1** Este Contrato estabelece os termos que regem as Listagens de publicação de um Desenvolvedor no GitHub Marketplace para Usuários Finais usarem Produtos do Desenvolvedor. Este Contrato é aplicável a todos os Produtos do Desenvolvedor, independentemente de serem distribuídos gratuitamente ou por uma taxa. O desenvolvedor concorda em usar o GitHub Marketplace apenas para fins permitidos por este Contrato. O desenvolvedor é o único responsável por seus Produtos do Desenvolvedor.

**2.2** O Desenvolvedor concede ao GitHub uma licença não exclusiva, internacional, transferível, sublicenciável, totalmente paga e isenta de royalties para processar a Listagem de qualquer forma (incluindo testá-la e exibi-la no Marketplace) e para exibir os Recursos da Marca do Desenvolvedor em conexão com o Marketplace.

**2.3** Além das licenças concedidas acima, o GitHub pode incluir Recursos da Marca do Desenvolvedor em qualquer Marketplace de marketing de material. Se o Desenvolvedor parar de distribuir um Produto do Desenvolvedor no Marketplace, o GitHub interromperá o uso dos Recursos da Marca dos produtos descontinuados.

**2.4** O Desenvolvedor deve incluir um contrato de licença de usuário final separado ("EULA") em seus Produtos do Desenvolvedor que regerá os direitos do Usuário Final em relação aos Produtos do Desenvolvedor. O Desenvolvedor reconhece e concorda que o EULA aplicável para cada Produto do Desenvolvedor é exclusivamente entre o Desenvolvedor e o Usuário Final. O GitHub não será responsável, nem terá qualquer responsabilidade, sob qualquer EULA.

**2.5** Salvo os direitos de licença concedidos neste Contrato, (a) o Desenvolvedor detém todos os direitos sobre os Produtos do Desenvolvedor; (b) cada parte detém todos os direitos que possui, independentemente deste Contrato, incluindo direitos previstos na Lei de Direitos Autorais dos EUA ou leis semelhantes de outras jurisdições; e (c) cada parte detém todos os direitos, titularidades de direitos e interesses em suas respectivas Características da Marca. Cada parte é responsável por proteger e fazer valer seus respectivos direitos e nenhuma das partes tem a obrigação de fazê-lo em nome da outra.

**2.6** O o GitHub terá o direito de fornecer o nome, endereço e outros detalhes de contato do Desenvolvedor a qualquer terceiro conforme exigido por lei ou que, a critério exclusivo do GitHub, afirme razoavelmente que o Desenvolvedor não possui todos os direitos de propriedade intelectual necessários sobre os Produtos do Desenvolvedor.

[3. RESTRIÇÕES E RESPONSABILIDADES](#3restrictions-and-responsibilities)
----------

Não obstante qualquer um dos requisitos estabelecidos na Seção 2 (Propósito e Outorga de Licença) acima, o uso do Marketplace pelo Desenvolvedor está explicitamente condicionado à adesão do Desenvolvedor a este Contrato, incluindo as restrições e requisitos de conformidade estabelecidos abaixo.

**3.1** O Desenvolvedor concorda que protegerá a privacidade e os direitos legais de todos os Usuários Finais relacionados ao uso dos Produtos do Desenvolvedor. Se um Usuário Final fornecer ao Desenvolvedor, ou o Produto do Desenvolvedor coletar, divulgar, acessar ou usar, Dados Pessoais do Usuário Final, então o Desenvolvedor deverá (a) informar aos Usuários Finais que tais informações estarão disponíveis para os Produtos do Desenvolvedor; (b) fornecer um aviso de privacidade e proteção legalmente adequados aos Usuários Finais; (c) obter o consentimento válido do Usuário Final conforme necessário e (d) cumprir todas as outras obrigações de privacidade de dados aplicáveis ​​ao Desenvolvedor.

**3.2** Para usar e acessar a API do GitHub, o Desenvolvedor deverá obter um Token tornando-se assinante. O Desenvolvedor não pode compartilhar seu Token com terceiros, deve manter tal Token e todas as informações de login seguras e deve usar o Token como o único meio do Desenvolvedor para acessar uma API do GitHub.

**3.3** O Desenvolvedor não se envolverá em nenhuma atividade com o Marketplace, incluindo a tentativa de distribuir qualquer Produto do Desenvolvedor que viole os Termos de Serviço do GitHub, incluindo [Políticas de uso aceitável do GitHub](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies). Além disso, o Desenvolvedor não tentará distribuir nenhum Produto de Desenvolvedor que:

* (i) contenha ou instale malware ou explorações ativas ou use nossa plataforma para explorar a distribuição (como uma parte de um comando ou sistema de controle);
* (ii) permita o download não autorizado de conteúdo ou mídia de streaming; ou
* (iii) desvie os usuários finais ou forneça links para qualquer outro site que imite o Marketplace ou se faça passar pelo Marketplace.

**3.4** Com relação aos Produtos do Desenvolvedor que interagem com tecnologia de IA generativa, incluindo as Extensões do GitHub Copilot, o Desenvolvedor irá:

* (i) testar o Produto do Desenvolvedor usando várias entradas para garantir que as saídas não violem este Contrato;
* (ii) notificar os usuários quando eles estiverem interagindo com conteúdo de IA generativa;
* (iii) adotar um mecanismo para que os Usuários Finais enviem comentários ao GitHub e ao Desenvolvedor relacionados a erros, bugs, saídas indevidas ou indesejadas; e
* (iv) informar aos usuários finais os casos de uso, as práticas recomendadas e as limitações apropriadas do Produto do Desenvolvedor.

**3.5** O Desenvolvedor não deve, de forma alguma, reempacotar ou revender o Marketplace, uma API do GitHub, Dados Pessoais ou Dados de Uso. O desenvolvedor não tem permissão para usar uma API do GitHub ou quaisquer Dados Pessoais ou Dados de Uso de qualquer maneira que prejudique ou possa prejudicar a segurança do Serviço, a API do GitHub, os Dados de uso ou quaisquer outros dados ou informações armazenados ou transmitidos usando o Marketplace. Além disso, o Desenvolvedor não deverá (a) interferir, modificar ou desativar quaisquer recursos, funcionalidades ou controles de segurança do Marketplace ou de uma API do GitHub; (b) contornar de qualquer forma quaisquer mecanismos de proteção para o Marketplace ou uma API do GitHub; ou (c) fazer engenharia reversa, descompilar, desmontar ou derivar o código-fonte, ideias subjacentes, algoritmos, estrutura ou forma organizacional do Marketplace ou de uma API do GitHub.

**3.6** O Desenvolvedor reconhece que o Desenvolvedor é o único responsável e que o GitHub não tem responsabilidade ou obrigação de qualquer tipo por qualquer aspecto dos Produtos do Desenvolvedor. O Desenvolvedor será o único responsável por:

* (i) fornecer aos Usuários Finais instruções sobre como instalar e usar seus Produtos do Desenvolvedor;
* (ii) pela criação e exibição de informações e do conteúdo nos Produtos do Desenvolvedor;
* (iii) garantir que seus Produtos do Desenvolvedor não violem ou infrinjam os direitos de propriedade intelectual de terceiros;
* (iv) garantir que os Produtos do Desenvolvedor não sejam ofensivos, profanos, obscenos, difamatórios ou ilegais;
* (v) garantir que seus Produtos do Desenvolvedor não contenham ou introduzam software malicioso no Marketplace, uma API do GitHub, quaisquer Dados de Uso ou outros dados armazenados ou transmitidos usando o Marketplace; e
* (vi) garantir que seus Produtos de Desenvolvedor não sejam projetados ou utilizados com a finalidade de enviar mensagens eletrônicas comerciais a quaisquer usuários, agentes ou Usuários Finais GitHub.com sem o seu consentimento.

**3.7** O Desenvolvedor respeitará e cumprirá as limitações técnicas e implementadas por políticas da API do GitHub e as restrições deste Contrato ao projetar e implementar Produtos do Desenvolvedor. O Desenvolvedor não deve violar nenhuma limitação de taxa explícita ao chamar ou utilizar a API do GitHub.

**3.8** Nenhuma cláusula deste Contrato impedirá qualquer uma das partes de desenvolver e/ou publicar aplicativos semelhantes ou que concorram com os aplicativos da outra parte.

[4. REMOÇÕES](#4takedowns)
----------

**4.1** Suas Remoções. Ao fornecer ao GitHub um aviso por escrito com trinta (30) dias de antecedência, você pode remover sua Listagem de distribuições futuras via Marketplace. Você deve continuar a cumprir este Contrato para qualquer Listagem já distribuída pelo Marketplace, incluindo, mas não se limitando a, requisitos de reembolso. A remoção do seu Anúncio de distribuição futura via Marketplace não (a) afeta os direitos de licença dos Usuários Finais que já compraram ou instalaram seu Anúncio ou (b) altera sua obrigação de entregar ou oferecer suporte ao Anúncio que foi comprado ou instalado anteriormente pelos usuários. Se você remover sua Listagem, o GitHub não divulgará o motivo da remoção.

**4.2** Revisão e Remoções do GitHub. O GitHub pode revisar ou testar sua Listagem quanto à conformidade com este Contrato, TdS do GitHub e quaisquer outros termos, obrigações, leis ou regulamentos aplicáveis. O GitHub mantém a discrição única e absoluta sobre quais Listagens estão incluídas no Marketplace. Você pode ser solicitado a fornecer informações sobre você (como identificação ou detalhes de contato) como parte do processo de registro no Marketplace ou como parte de seu uso contínuo do Marketplace. Você concorda que todas as informações que fornecer ao Marketplace serão precisas, corretas e atualizadas. Como parte da especificação do seu Anúncio, o GitHub pode solicitar que você inclua no arquivo do seu Anúncio informações como seu nome e endereço de e-mail. O GitHub pode usar essas informações ao apresentar a Listagem em nosso diretório ou para outros usos.

Se o GitHub for notificado por você ou de outra forma tomar conhecimento e determinar, a seu exclusivo critério, que uma Listagem ou qualquer uma de suas partes ou suas Características de Marca:

* (i) viola os Termos deste Contrato ou os Termos de Uso;
* (ii) a exibição da Listagem está afetando a integridade dos servidores do GitHub (ou seja, os usuários não podem acessar tal conteúdo ou têm dificuldade de acessar);
* (iii) é considerada pelo GitHub como estar adicionando risco indevido aos dados dos Usuários Finais do Marketplace ou prejudicando a experiência do usuário do Marketplace ou GitHub; ou
* (iv) está sujeita a reclamações de Usuários Finais em relação à violação do seu EULA.

o GitHub poderá: suspender a transferência de Dados Pessoais para o seu Produto do Desenvolvedor; proibir a coleta e o processamento de Dados Pessoais através do seu Produto de Programador; remover a Listagem do Marketplace; sinalizar, filtrar ou modificar materiais relacionados (incluindo, mas não limitado a, descrições, capturas de tela ou metadados); ou reclassificar a Listagem a seu exclusivo critério. Se o GitHub executar qualquer uma dessas ações em sua Listagem, você poderá recorrer da ação do GitHub por meio do [Processo de Apelação e Restabelecimento do GitHub](/pt/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)

**4.3** Atualizações do Produto do Desenvolvedor. Ocasionalmente, o GitHub pode verificar se há atualizações disponíveis para a Listagem, incluindo, entre outras, correções de bugs ou funcionalidades aprimoradas. Se você atualizar seu Anúncio para o Marketplace, você concorda que tal atualização será automaticamente solicitada, baixada e instalada sem aviso prévio. O GitHub não garante o tempo de tais atualizações. As atualizações de uma Listagem estão sujeitas aos mesmos termos e condições que a Listagem.

**4.4** Remoções do Usuário Final. Se um Usuário Final usar seu Produto Desenvolvedor de uma forma que viole os Termos, temos o direito de suspender ou rescindir o acesso desse Usuário Final ao Produto Desenvolvedor sem qualquer responsabilidade perante você.

[5. DECLARAÇÕES, GARANTIAS E ACORDOS](#5representations-warranties-and-covenants)
----------

**5.1** O Desenvolvedor deve informar os Usuários Finais sobre os Dados Pessoais que serão transmitidos ao Aplicativo do Desenvolvedor a partir do Serviço e que os termos do Desenvolvedor controlarão a privacidade, segurança ou integridade de tais Dados Pessoais. Na medida que os Aplicativos do Desenvolvedor armazenam, processam ou transmitem Dados Pessoais, nem o Desenvolvedor nem o Aplicativo do Desenvolvedor irão, sem o consentimento prévio apropriado do usuário ou exceto na medida exigida pela lei aplicável,

* (i) modificar o conteúdo dos Dados Pessoais de uma maneira que afete adversamente a integridade dos Dados Pessoais;
* (ii) divulgar os Dados Pessoais para terceiros; ou
* (iii) usar os Dados Pessoais para qualquer finalidade que não seja fornecer a funcionalidade do Aplicativo do Desenvolvedor aos usuários desse Aplicativo do Desenvolvedor.

O Desenvolvedor também manterá e processará todos os Dados Pessoais de acordo com as medidas de privacidade e segurança razoavelmente adequadas para preservar a confidencialidade e segurança de todos os Dados Pessoais e todas as leis e regulamentos de privacidade aplicáveis.

**5.2** O Desenvolvedor concorda que cumprirá o Adendo de Proteção de Dados do GitHub.

**5.3** Você oferece suporte ao seu Produto do Desenvolvedor. O Desenvolvedor será o único responsável pelo suporte e manutenção de seus Produtos de Desenvolvedor e quaisquer reclamações sobre seus Produtos de Desenvolvedor. Suas informações de contato de suporte serão exibidas em cada página de detalhes do aplicativo e disponibilizadas aos usuários para fins de suporte ao cliente. A falha em fornecer suporte adequado para seus produtos do desenvolvedor pode resultar em exposição reduzida do produto ou, em alguns casos, remoção do Marketplace ou de qualquer outro lugar em GitHub.com onde os produtos do desenvolvedor comprados ou baixados anteriormente são armazenados em nome dos usuários.

**5.4** O Desenvolvedor declara e garante que: (i) seus Produtos do Desenvolvedor e Características da Marca do Desenvolvedor não violam e não violarão, se apropriarão indevidamente ou infringirão os direitos de propriedade intelectual de terceiros; (ii) O Desenvolvedor cumprirá todas as leis e regulamentos aplicáveis, incluindo este Contrato e os Termos de Serviço do GitHub, e manterá todas as permissões necessárias para desenvolver, implementar e distribuir seus Produtos do Desenvolvedor; (iii) seus Produtos do Desenvolvedor não contêm e não conterão nem introduzirão qualquer software malicioso; (iv) seus Produtos do Desenvolvedor não são projetados ou utilizados com a finalidade de enviar mensagens eletrônicas comerciais a quaisquer clientes, agentes ou Usuários Finais do GitHub sem o seu consentimento; (v) O Desenvolvedor tem todo o direito, poder e autoridade para conceder as licenças concedidas ao GitHub e aos Usuários Finais aqui; e (vi) quaisquer imagens e textos usados ​​para comercializar os Produtos do Desenvolvedor ou que o Desenvolvedor tenha carregado no Marketplace são verdadeiros, precisos e não têm a intenção de enganar ou confundir o Usuário Final.

**5.5** Aviso de Isenção de Responsabilidade de Garantias. Todos os aspectos do Marketplace e da API do GitHub, incluindo todos os componentes de servidor e rede, são fornecidos "no estado em que se encontram" e "conforme disponíveis", sem quaisquer garantias de qualquer tipo. O GitHub se isenta expressamente de todas e quaisquer garantias na máxima extensão permitida por lei, sejam expressas ou implícitas, incluindo, mas não se limitando a, quaisquer garantias implícitas de comercialização, título, adequação a uma finalidade específica e não violação. O desenvolvedor reconhece que o GitHub não garante que o Marketplace ou uma API do GitHub serão ininterruptos, oportunos, seguros, livres de erros ou livres de vírus, malware ou worms (também conhecidos como código de computador ou outra tecnologia projetada especificamente para interromper, desativar, ou danificar seu software, hardware, sistema de computador ou rede) e nenhuma informação ou conselho obtido pelo desenvolvedor do GitHub ou por meio do Marketplace ou de uma API do GitHub criará qualquer garantia não expressamente declarada nestes termos. O GitHub não é responsável e isenta-se especificamente de qualquer responsabilidade por qualquer uso não autorizado de Produtos do Desenvolvedor fora do Marketplace.

[6. APLICATIVOS OU PRODUTOS PAGOS](#6paid-applications-or-products)
----------

**6.1** O GitHub será o comerciante registrado para Produtos do Desenvolvedor comprados por Usuários Finais via Marketplace.

**6.2** Registro O desenvolvedor será obrigado a fornecer informações sobre você (como identificação ou detalhes de contato) como parte do processo de registro e integração no Marketplace ou como parte do seu uso contínuo do Marketplace, incluindo, mas não limitado a: (i) nome, (ii) endereço, (iii) número de telefone, (iv) endereço de email e (v) detalhes da conta de pagamento. O GitHub pode tornar públicas as informações do Desenvolvedor no Marketplace e reter as informações de registro do Desenvolvedor conforme exigido pela lei aplicável.

**6.3** Preços. Os preços das Listagens de Aplicativos do Desenvolvedor serão definidos em dólares americanos (USD). O desenvolvedor tem controle total sobre a definição de preços para cada Listagem. Os preços que você definir para os produtos do desenvolvedor determinarão o valor do pagamento que você receberá. O GitHub remeterá 95% do preço de venda em USD sem redução de impostos, exceto por quaisquer impostos retidos na fonte exigidos pela lei aplicável. Os 5% restantes do preço de venda serão alocados e retidos pelo GitHub. O GitHub enviará sua parte do primeiro pagamento dentro de 90 dias após a conclusão do registro. Após a primeira remessa, o GitHub enviará sua parte dos pagamentos no final do mês.

**6.4** Reembolsos. Você será responsável por especificar os termos e condições referentes a reembolsos para seus Usuários Finais. Em nenhum caso o GitHub será responsável por fornecer qualquer suporte para reembolsos, nem o GitHub será responsável pelo pagamento de qualquer reembolso.

[7. PROPRIEDADE](#7ownership)
----------

Sujeito às licenças limitadas expressamente fornecidas neste Contrato, nada neste Contrato transfere ou cede a uma parte quaisquer direitos de propriedade intelectual da outra parte em suas Características da Marca ou outra tecnologia, e nada neste Contrato transfere ou cede a uma parte qualquer um dos direitos de propriedade intelectual de outra parte.

[8. LIMITAÇÃO DE RESPONSABILIDADE](#8limitation-of-liability)
----------

Sob nenhuma circunstância e sob nenhuma teoria legal (seja por contrato, ato ilícito, negligência ou de outra forma) o GitHub ou suas afiliadas, executivos, diretores, funcionários, agentes ou fornecedores serão responsáveis ​​perante o desenvolvedor ou qualquer terceiro sob este contrato por quaisquer danos indiretos, incidentais, especiais, exemplares, consequenciais, punitivos ou outros danos semelhantes, incluindo lucros cessantes, perda de vendas ou negócios, perda de dados, interrupção de negócios ou qualquer outra perda incorrida pelo Desenvolvedor ou qualquer terceiro em conexão com este Contrato, independentemente de o Desenvolvedor foi avisado da possibilidade ou poderia ter previsto tais danos, não obstante qualquer disposição em contrário neste Contrato, a responsabilidade agregada do GitHub junto ao Desenvolvedor ou qualquer terceiro decorrente deste Contrato não deverá exceder US$ 500 (quinhentos dólares americanos).

[9. INDENIZAÇÃO](#9indemnification)
----------

Na extensão máxima permitida pelas leis aplicáveis, o Desenvolvedor concorda em defender, indenizar e isentar o GitHub, suas afiliadas e seus respectivos diretores, executivos, funcionários e agentes de e contra todos e quaisquer requerimentos judiciais ou extrajudiciais, ações, processos ou procedimentos, bem como por perdas, obrigações, indenizações, custos e despesas (incluindo honorários advocatícios razoáveis) decorrentes ou relacionados a (a) uso do Marketplace pelo Desenvolvedor em violação deste Contrato, dos Termos ou de quaisquer leis ou regulamentos aplicáveis; (b) Produtos do Desenvolvedor que infrinjam qualquer direito autoral, marca registrada, segredo comercial, patente ou outro direito de propriedade intelectual de terceiros; (c) qualquer perda ou divulgação de dados ou informações pessoais por Produtos do Desenvolvedor e (d) EULA do Desenvolvedor (ou TdS).

[10. RESCISÃO](#10termination)
----------

**10.1** Este Contrato continuará sendo aplicado até que seja rescindido por qualquer uma das partes, conforme estabelecido abaixo.

**10.2** Qualquer uma das partes pode rescindir este Contrato por qualquer motivo mediante notificação por escrito com trinta (30) dias de antecedência. Durante o período de 30 dias, os termos em vigor no momento do aviso de rescisão prevalecerão.

**10.3** O GitHub pode rescindir este Contrato a qualquer momento se (a) você tiver violado qualquer disposição deste Contrato ou (b) o GitHub for obrigado a fazê-lo por lei.

**10.4** Efeitos da Rescisão ou Término por parte do Desenvolvedor. Ao receber aviso prévio por escrito de trinta (30) dias de rescisão do Desenvolvedor, o Desenvolvedor será impedido de aceitar novos clientes via Marketplace. Quaisquer taxas pendentes serão remetidas após a rescisão e remoção do Produto do Desenvolvedor do Marketplace. Se a rescisão for iniciada como resultado de uma modificação do GitHub a estes termos (Seção 11), os termos em vigor imediatamente antes de tal modificação prevalecerão durante o período de aviso de 30 dias.

**10.5** As obrigações nas Seções 2, 3, 4, 5, 8, 9 e 12-18 e o Adendo de Proteção de Dados sobreviverão a qualquer expiração ou rescisão deste Contrato.

[11. MODIFICAÇÃO](#11modification)
----------

O desenvolvedor reconhece e concorda que o GitHub pode modificar este Contrato, os Termos de Serviço do Marketplace, a API do GitHub, as Políticas gerais de API, a Declaração de Privacidade do GitHub, os Termos de serviço do Programa de desenvolvedor do GitHub e os TdS do GitHub.com de tempos em tempos (uma "Modificação"). Todas as Modificações devem ser comunicadas através do Marketplace, do site do GitHub em [www.GitHub.com](http://www.GitHub.com) ou através de uma forma de comunicação direta do GitHub para o Desenvolvedor. O Desenvolvedor também reconhece e concorda que tais Modificações podem ser implementadas a qualquer momento e sem qualquer aviso ao Desenvolvedor. O Desenvolvedor deverá, dentro de trinta (30) dias a partir da data do primeiro aviso de quaisquer Modificações (ou período de tempo menor especificado no aviso das Modificações) (o "Período de Conformidade") cumprir tais modificações implementando e usando a versão mais atual da API do GitHub na versão mais atual dos Produtos do Desenvolvedor e fazer quaisquer alterações nos Produtos do Desenvolvedor que possam ser necessárias como resultado de tais Modificações. O Desenvolvedor reconhece que uma Modificação pode ter um efeito adverso nos Produtos do Desenvolvedor, incluindo, entre outros, alterar a maneira como os aplicativos se comunicam com uma API do GitHub. O GitHub não terá qualquer tipo de responsabilidade para com o Desenvolvedor ou qualquer Usuário Final com relação a tais Modificações ou quaisquer efeitos adversos resultantes de tais Modificações. O acesso contínuo do desenvolvedor ou o uso do Marketplace ou de uma API do GitHub após o Período de Conformidade constituirá uma aceitação vinculante das Modificações em questão.

[12. CESSÃO; ACORDO INTEGRAL; REVISÕES](#12assignment-entire-agreement-revisions)
----------

**12.1** O Desenvolvedor não pode, direta ou indiretamente, por força de lei ou de outra forma, ceder todo ou qualquer parte deste Contrato ou dos direitos do Desenvolvedor sob este Contrato nem delegar o desempenho dos deveres do Desenvolvedor sob este Contrato sem prévia autorização por escrito do GitHub. Os direitos concedidos neste Contrato podem ser cedidos ou transferidos pelo GitHub sem a aprovação prévia do Desenvolvedor. Além disso, o GitHub pode delegar suas responsabilidades ou obrigações sob este Contrato sem o consentimento do Desenvolvedor.

**12.2** Este Contrato, juntamente com os TdS, constituem o acordo integral entre as partes com relação ao objeto deste Contrato. A falha do GitHub em aplicar a qualquer momento qualquer disposição deste Contrato não constitui uma renúncia a essa disposição ou a qualquer outra disposição deste Contrato.

[13. INDEPENDÊNCIA DAS CLÁUSULAS](#13severability)
----------

Se qualquer parte deste Contrato for considerada inexequível, o restante do Contrato permanecerá em pleno vigor e efeito.

[14. RELACIONAMENTO ENTRE AS PARTES](#14-relationship-of-the-parties)
----------

As partes são prestadoras de serviços. Este Contrato não cria uma parceria, franquia, joint venture, representação, relação fiduciária nem vínculo empregatício entre as partes. O desenvolvedor concorda que cada membro do grupo de empresas ao qual o GitHub pertence será um terceiro beneficiário deste Contrato e que essas outras empresas terão o direito de aplicar diretamente e confiar em qualquer disposição deste Contrato que confira um benefício ou concessões um direito a favor ou GitHub. Nenhuma outra pessoa, empresa ou entidade legal será um terceiro beneficiário do Contrato.

[15. NOTIFICAÇÃO](#15-notice)
----------

As notificações para o GitHub podem ser enviadas por e-mail para [legal-support@github.com](mailto:legal-support@github.com). Se o Cliente desejar formalizar a notificação de serviço no GitHub, ela deverá ser feita por meio do agente registrado do GitHub: GitHub, Inc., c/o Corporation Service Company 2710 Gateway Oaks Drive, Suite 150N Sacramento, CA 95833-3505. As notificações devem ser feitas por escrito e serão tratadas como entregues na data de recebimento no endereço, data mostrada no recibo de devolução, data de transmissão do e-mail ou data na confirmação de entrega do correio. Todos os avisos a serem fornecidos pelo GitHub ao Desenvolvedor sob este Contrato podem ser entregues por escrito (i) por serviço de entrega noturno reconhecido nacionalmente ("Courier") ou correio dos EUA para o endereço de contato fornecido pelo Desenvolvedor ao GitHub; ou (ii) correio eletrônico para o endereço de correio eletrônico fornecido pelo Desenvolvedor.

[16. LEI APLICÁVEL](#16-governing-law)
----------

Este Contrato será regido e interpretado de acordo com as leis do Estado da Califórnia e as leis federais dos Estados Unidos. Qualquer ação ou processo legal será movido exclusivamente nos tribunais federais ou estaduais localizados no Distrito Norte da Califórnia. As partes concordam com a jurisdição pessoal nesse distrito.

[17. RESTRIÇÕES DE EXPORTAÇÃO](#17-export-restrictions)
----------

Os Produtos do Desenvolvedor distribuídos pelo Marketplace podem estar sujeitos a controles ou restrições de exportação por parte dos Estados Unidos ou de outros países ou territórios. O Desenvolvedor concorda em cumprir todas as leis e regulamentos de exportação aplicáveis internacionais e ​​dos EUA. Essas leis podem incluir restrições sobre destinos, conteúdo e/ou Usuários Finais.

[18. DADOS DE USO](#18-usage-data)
----------

Para operar e melhorar o Marketplace, o GitHub pode coletar Dados de uso do Marketplace ou de uma API do GitHub ou em qualquer lugar que Produtos do desenvolvedor comprados ou baixados anteriormente sejam armazenados em nome dos usuários finais pelo GitHub. Os Dados de Uso serão mantidos de acordo com a Declaração de Privacidade do GitHub em vigor. Dados de uso limitado podem estar disponíveis para uso pelo desenvolvedor a critério exclusivo do GitHub.

[19. ACESSO DE PRÉ-LANÇAMENTO](#19-pre-release-access)
----------

Se você tiver uma Listagem em uma parte do Marketplace que esteja em um status de pré-lançamento beta ou semelhante, seu uso dessa parte será regido pelos [Termos de Licença de Pré-lançamento do GitHub](/pt/site-policy/github-terms/github-pre-release-license-terms).

[Adendo 1: Adendo de Proteção de Dados](#adendo-1-adendo-de-proteção-de-dados)
==========

Este Adendo de Proteção de Dados (este "Adendo") está anexado e faz parte do Contrato de Desenvolvedor do GitHub Marketplace entre você e o GitHub (o "Contrato"). Os termos não definidos neste Adendo terão os significados atribuídos a eles no Contrato. Em caso de conflito ou inconsistência, os termos deste Adendo substituirão os do Contrato.

**A1-1. Finalidade e Escopo** O GitHub mantém Dados Pessoais de indivíduos do mundo todo, alguns dos quais são residentes de países e áreas com fortes leis de proteção de dados. Este Adendo estabelece suas responsabilidades quando você recebe e processa Dados Pessoais do GitHub.

**A1-2. Definições**

* (a) "Leis de Proteção de Dados Aplicáveis" significa quaisquer leis, regulamentos, estruturas regulatórias ou outras legislações relacionadas ao processamento e uso de Dados Pessoais, conforme aplicável ao Contrato, incluindo:
  * O Regulamento Geral de Proteção de Dados da UE 2016/679 ("GDPR"), juntamente com quaisquer leis ou regulamentos nacionais equivalentes ou equivalentes;
  * A Lei de Privacidade do Consumidor da Califórnia de 2018, Cal. Civil Código §§1798.100 e segs. (“CCPA”); e
  * A Lei de Proteção de Dados do Reino Unido de 2018 e a implementação do GDPR nela contida.

* (b) "Dados Pessoais" significa qualquer informação relacionada a um usuário final individual do GitHub, cliente ou funcionário que possa, isoladamente ou em conjunto com outras informações, identificá-lo, seja ela fornecida pelo GitHub para processamento pelo desenvolvedor ou gerado pelo desenvolvedor no curso do cumprimento de suas obrigações sob este Contrato.
* (c) "Processamento" significa qualquer operação ou conjunto de operações executadas nos Dados Pessoais, por meio manual ou automatizado, incluindo coleta, gravação, organização, armazenamento, adaptação, alteração, recuperação, consulta, uso, divulgação por transmissão, disseminação ou disponibilização, bloqueio, apagamento ou destruição.

**A1-3. Conformidade com as Leis de Transferência de Dados**

* (a) Conformidade do GitHub. O GitHub está em conformidade com as leis de proteção de dados aplicáveis. O GitHub conta com Cláusulas Contratuais Padrão ("SCCs") para todas as transferências para fora da União Europeia, Espaço Econômico Europeu, Reino Unido e Suíça para fornecer seus serviços. O GitHub também está em conformidade com a Framework de Privacidade dos Dados para UE/EUA (DPF para UE/EUA), a Extensão do Reino Unido à DPF para UE/EUA e Framework de Privacidade dos Dados para Suíça/EUA (DPF para Suíça/EUA) conforme estabelecido pelo Departamento de Comércio dos EUA. O GitHub certificou ao Departamento de Comércio dos EUA que adere aos Princípios da Framework de Privacidade dos Dados para UE/EUA (Princípios da DPF para UE/EUA) no que diz respeito ao processamento de Dados Pessoais recebidos da União Europeia com base no DPF para UE/EUA e do Reino Unido (e Gibraltar) com base na Extensão do Reino Unido à DPF para UE/EUA. O GitHub certificou ao Departamento de Comércio dos EUA que adere aos Princípios da Framework de Privacidade dos Dados para Suíça/EUA (Princípios da DPF para Suíça/EUA)) com relação ao processamento de Dados Pessoais recebidos da Suíça com base na DPF para Suíça/EUA.
* (b) Conformidade do Desenvolvedor. O Desenvolvedor declara e garante que (i) cumprirá as Leis de Proteção de Dados Aplicáveis; e (ii) cumprir os requisitos do Espaço Econômico Europeu e da lei suíça de proteção de dados em relação à coleta, uso, transferência, retenção e outros processamentos de Dados Pessoais do Espaço Econômico Europeu, Reino Unido e Suíça. Todas as transferências de Dados pessoais a um terceiro país ou a uma organização internacional estarão sujeitas a proteções adequadas, conforme descrito no Artigo 46 do GDPR, e tais transferências e proteções serão documentadas de acordo com o Artigo 30(2) do GDPR.

**A1-4. Proteção de Dados**

* (a) Notificação. O Desenvolvedor deve fornecer aos Usuários Finais sua política de privacidade, que se identifica como responsável pela coleta, processamento, privacidade, segurança e integridade de todos os dados que coleta do Usuário Final. O Desenvolvedor não deve alegar que está coletando Dados Pessoais em nome do GitHub. A política de privacidade do desenvolvedor deve fornecer ao Usuário Final todas as informações legalmente exigidas sobre acesso, coleta, armazenamento e finalidade de processamento de Dados Pessoais, com quem os Dados Pessoais são compartilhados e em qual país ou países os Dados Pessoais serão armazenados.
* (b) Limitação de Propósito.
  * (i) O GitHub fornecerá ao Desenvolvedor elementos de Dados Pessoais com a finalidade de estabelecer e facilitar um relacionamento entre o Desenvolvedor e o Usuário Final e permitir que o Desenvolvedor forneça serviços ao Usuário Final. O Desenvolvedor deve limitar seu uso dos Dados Pessoais a essa finalidade, a menos que o Usuário Final concorde em permitir usos diferentes.
  * (ii) O Desenvolvedor deve processar e comunicar os Dados Pessoais a terceiros apenas para os propósitos limitados e específicos de fornecer seus serviços ao Usuário Final conforme descrito em seu contrato com o Usuário Final, a menos que o Usuário Final concorde em permitir usos diferentes.

* (c) Qualidade e Proporcionalidade dos Dados. O Desenvolvedor deve manter os Dados Pessoais sempre precisos e atualizados. O Desenvolvedor deve coletar apenas Dados Pessoais apropriados e necessários para fornecer o serviço.
* (d) Segurança. O Desenvolvedor deve tomar todas as medidas de segurança razoáveis apropriadas aos riscos, como contra destruição acidental ou ilegal, ou perda acidental, alteração, divulgação ou acesso não autorizado, apresentados pelo processamento dos Dados Pessoais.
* (e) Retenção e Exclusão dos Dados. Mediante solicitação razoável do GitHub, a menos que proibido por lei, o Desenvolvedor deve devolver ou destruir todos os Dados Pessoais e dados relacionados em todos os locais onde estão armazenados depois que não forem mais necessários para os propósitos limitados e especificados para os quais foram coletados.
* (f) Subprocessamento e Transferência Progressiva. O Desenvolvedor é responsável por transferências progressivas de Dados Pessoais para seus subprocessadores. Caso o Desenvolvedor precise transferir os Dados Pessoais para um terceiro, ou o Desenvolvedor instale, use ou permita que serviços de terceiros processem os Dados Pessoais em nome do Desenvolvedor, o Desenvolvedor deve garantir que o terceiro fornecerá pelo menos o mesmo nível de proteção de privacidade conforme exigido neste documento.

**A1-5. Uso de Dados Pessoais**

* (a) Uso Permitido. O Desenvolvedor pode processar os Dados Pessoais apenas para os propósitos estabelecidos na Seção 4(b)(i), e nenhum outro propósito.
* (b) Não Usar em Marketing. O Desenvolvedor não deve usar Dados Pessoais para fins de publicidade de bens ou serviços de terceiros e não pode vender Dados Pessoais para terceiros.
* (c) Decisões Automatizadas. Caso o Desenvolvedor tome decisões automatizadas que afetem os direitos do Usuário Final, incluindo situação profissional, crédito ou saúde, o Desenvolvedor deverá notificar o Usuário Final.

**A1-6. Conformidade**

O Desenvolvedor disponibilizará sua Declaração de Privacidade, Política de Privacidade, Aviso de Privacidade ou qualquer documentação semelhante para o GitHub e o Usuário Final. O desenvolvedor também notificará quaisquer relatórios de conformidade relevantes.

**A1-7. Rescisão**

* (a) Retirada. No caso de o Desenvolvedor violar suas obrigações de manter um nível adequado de proteção de privacidade, o GitHub pode tomar medidas de acordo com a Seção 4 (Remoções) ou a Seção 10 (Rescisão).
* (b) Rescisão. O GitHub pode rescindir este Contrato sem prejuízo de quaisquer outras reivindicações legais ou patrimoniais no caso de:
  * (i) o Desenvolvedor notifica o GitHub de que não pode mais cumprir suas obrigações de privacidade, incluindo a perda da certificação do Developer Privacy Shield;
  * (ii) as atividades de transferência, coleta ou processamento de Dados Pessoais foram temporariamente suspensas por mais de um mês de acordo com 7(a);
  * (iii) o Desenvolvedor está em violação substancial ou persistente de quaisquer garantias ou representações sob este Adendo de Proteção de Dados;
  * (iv) o Desenvolvedor não está mais realizando negócios, é dissolvido, entra em liquidação ou um pedido de liquidação é feito em nome do Desenvolvedor.

* (c) Notificação. Caso o Desenvolvedor determine que não pode mais cumprir suas obrigações de privacidade sob este Contrato, ele deverá notificar o GitHub imediatamente.
  Caso o Desenvolvedor tenha sido certificado no Privacy Shield e permita que essa certificação expire ou não possa permanecer certificado no Privacy Shield, o Desenvolvedor deve notificar o GitHub imediatamente.
* (d) Após a rescisão, o Desenvolvedor deverá:
  * (i) tomar medidas razoáveis e apropriadas para interromper o processamento de Dados Pessoais;
  * (ii) no prazo de trinta dias após a rescisão, excluir qualquer armazenamento de Dados Pessoais pelo Desenvolvedor em nome do GitHub; e
  * (iii) fornecer ao GitHub uma garantia razoável de que o Desenvolvedor parou de processar os Dados Pessoais e excluiu os Dados Pessoais armazenados.

**A1-8. Responsabilidade pelo Processamento de Dados**

* Responsabilidade Direta. O desenvolvedor será responsável perante o GitHub por danos reais causados por qualquer violação deste Adendo sujeito aos termos da Seção 8, Limitação de Responsabilidade.
