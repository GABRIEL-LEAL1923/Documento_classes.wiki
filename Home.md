# 1. Visão Geral
O modelo de diagrama de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. O diagrama utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão. Isto com o objetivo de tornar o sistema simples e eficaz no gerenciamento de infrações.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="768" height="896" alt="image" src="https://github.com/user-attachments/assets/7261f08a-29a7-42c0-ba9c-b01852d87d93" />

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, Email, Senha, Telefone, CPF, Data de nascimento.|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|Matricula, Curso, Reincidência.|
|Responsável|Subclasse de pessoa que representa o Responsável do estudante (Aluno).|Matricula (Aluno), Parentesco.|
|Servidor|Subclasse de pessoa. Representa o Servidor (Coordenação, Direção de ensino, professor, Direção geral etc.) da instituição.|Siape, Cargo.|
|Curso|Classe que armazena dados gerais do curso.|Nome, Coordenador, Lista de professores, Lista de turmas.|
|Infração|Classe que registra infrações aplicadas a determinado aluno.| Nome do aluno, Matricula, Curso, Tipo, Penalidade.|
|Tipo Infração|Classe que registra os tipos pré-determinados de infrações.| ID_Infração, Tipo, Causa, data/hora.|
|Penalidade|Classe responsável por representar o tipo e grau de penalidade sofrido pelo aluno.|Advertência, Descrição, Status, Prazo, Assinatura.|
|Assinatura|Classe responsável por registrar se o aluno e o responsável tiveram ciência da infração cometida.|Assinatura, ID da assinatura.|
|Notificação|Classe que tem o objetivo de armazenar e enviar dados, notificando o responsável e o aluno sobre a infração e seus processos (Penalidade, Assinatura).|Descrição, Data, Infração.|
|Reincidência|classe que armazena o número de reincidências cometidas, funcionando como um de histórico do aluno.|Matrícula, Historico de reincidência, Descrição, Gravidade, Data/Hora.|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||senha|String(10)|Senha para acesso ao sistema.|Obrigatorio, Único|
||telefone|int|Número telefone para comunicação por parte dos Servidores.|Obrigatório|
||CPF|int|Número CPF do usuário para cadastro.|Chave primária|
||Data de nascimento|String(20)|Data de nascimento do usuário.|Obrigatorio, Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||Curso| Curso |Curso que que o aluno frequenta.|Chave estrangeira|
||Reincidência| Reincidência |Histórico de reincidência do aluno.|chave estrangeira|
||||||
|Responsável|ID Responsável|int| Identificador de responsável.| Chave primária|
||matricula|chave estrangeira|Liga responsável ao Aluno.| Chave estrangeira|
||Parentesco|string(50)|Define o parentesco do aluno, a qual o responsável tem responsabilidade.| Obrigatório|
||||||
|Servidor|siape|string(50)|Identificação do servidor.| Chave prímaria|
||Cargo|Chave estrangeira (Curso)|Cargo em que o servidor está vinculado.|Chave estrangeira|
||||||
|Curso| nome |string(70)|Nome do curso cadastrado.| Obrigatório|
||Coordenador |string(100)|Nome do servidor responsável pela coordenação do curso.| Obrigatório, Único|
||Lista_professores |lista()|Lista de professores pertencentes ao curso.| Obrigatório|
||Lista_turmas |lista()|Lista de turmas em que cursa o curso.| Obrigatório|
||||||
|Infração|ID_infração|int|Identificador da infração.| Chave primária|
||nome do aluno|string(100)|Nome do aluno para ciência de quem ocasionou a infração.|Obrigatório|
||Matricula|string(50)|Número da matricula do aluno.|Obrigatório, Único|
||Curso| Curso |Nome do curso do infrator| Chave estrangeira|
||Tipo|Tipo Infração|Tipo de infração pelo grau (simples, grave, gravissíma).|Chave estrangeira|
||Penalidade|Penalidade|Recebe a penalidade como complemento de qual advertencia o aluno sofrerá.|Chave estrangeira|
||||||
|Penalidade|Advertencia|string(70)|Tipo de advertencia aplicada.| Obrigatório|
||Descrição|string(200)| Breve descrição de o porque o aluno recebe tal penalidade.| Obrigatório|
||Assinatura|chave estrangeira (Assinatura)| Recebe Assinatura da ciência do aluno e responsável.| Chave estrangeira|
||||||
|Assinatura|validação|booleano| Recebe a assinatura (Ciência) do aluno e responsável.| Chave estrangeira|
|ID da assinatura|Identificador|int| Número identificador da assinatura.| Chave primária|
||||||
|Notificação|Descrição|string(200)| Recebe a descrição de infração e notifica alunos e responsáveis.| Obrigatório|
|Data e Hora||string(50)| Data/Hora da notificação| Obrigatório|
|Infração|Infração|infração|Recebe a infração e as demais caracteristicas e as envia, em um "pacote".| Chave estrangeira|
||||||
|Reincidência|Matricula|Matricula|Recebe a matricula do aluno para armazenar seu histórico.| Chave estrangeira|
||Histórico de reincidência|lista()|Armazena o histórico de reincidência do aluno, dados vindos de infração.|Obrigatório|
||Descrição|string(100)|Breve descrição do servidor sobre as reincidências do aluno.|Obrigatório|
||Gravidade|string(50)|Gravidade das Reincidências, esta definida por meio de repetições da mesma atividade classificadas por grave, gravissíma.|Obrigatório|
||Data e Hora|int|Data e Hora em que o caso de Reincidência ocorreu.|Obrigatório| 
||||||### # 