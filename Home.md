# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão. Isto com o objetivo de tornar o sistema simples e eficaz no gerenciamento de infrações.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
![novo_Diagrama_classes drawio](https://github.com/user-attachments/assets/b93919a3-ebb6-435f-9ba0-b8569d7f19d0)

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, Email, Senha, Telefone, CPF, Data de nascimento.|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|Matricula, Curso, Reincidência.|
|Responsável|Subclasse de pessoa que representa o Responsável do estudante (Aluno).|Matricula (Aluno), Parentesco.|
|Servidor|Subclasse de pessoa. Representa o Servidor (Coordenação, Direção de ensino, professor, Direção geral etc.) da instituição.|Siape, Cargo.|
|Curso|Classe que armazena dados gerais do curso.|Nome, Coordenador, Lista de professores, Lista de turmas.|
|Infração|Classe que registra infrações aplicadas a determinado aluno.| Nome do aluno, Matricula, Curso, Tipo, Causa, Data/Hora, Penalidade.|
|Penalidade|Classe responsável por representar o tipo e grau de penalidade sofrido pelo aluno.|Advertência, Descrição, Assinatura.|
|Assinatura|Classe responsável por registrar se o aluno e o responsável tiveram ciência da infração cometida.|Assinatura, ID da assinatura.|
|Notificação|Classe que tem o objetivo de armazenar e enviar dados, notificando o responsável e o aluno sobre a infração e seus processos (Penalidade, Assinatura).|Descrição, Data, Infração.|
|Reincidência|classe que armazena o número de reincidências cometidas, funcionando como um de histórico do aluno.|Matricula, Historico de reincidência, Descrição, Gravidade, Data/Hora.|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||senha|String(10)|Senha para acesso ao sistema.|Obrigatorio, Único|
||telefone|int|Número telefone para comunicação por parte dos Servidores.|Obrigatório|
||CPF|int|Número CPF do usuário para cadastro.|Obrigatório, Único|
||Data de nascimento|int|Data de nascimento do usuário.|Obrigatorio, Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||Curso|chave estrangeira|Curso que que o aluno frequenta.|Chave estrangeira|
||Reincidência|chave estrangeira|Histórico de reincidência do aluno.|chave estrangeira|
||||||
|Responsável|matricula|É liga responsável ao Aluno.|Chave estrangeira, Obrigatório, Único|
|Parentesco|string(50)|Define o parentesco do aluno, a qual o responsável tem responsabilidade.|Obrigatório,Único|
||||||
|Servidor|siape|string(50)|Identificação do servidor.|Obrigatório, Único, Chave prímaria|
||Cargo|string(70)|Cargo em que o servidor está vinculado.|Obrigatório, Chave estrangeira de curso|
||||||
|Curso|nome|string(70)|Nome do curso cadastrado.|Obrigatório|
||coordenador|string(100)|Nome do servidor responsável pela coordenação do curso.|Obrigatório, Único|
||lista de professores|lista()|Lista de professores pertencentes ao curso.|Obrigatório|
||lista de turmas|lista()|Lista de turmas em que cursa o curso.|Obrigatório|
||||||
|Infração|nome do aluno|string(100)|Nome do aluno para ciência de quem ocasionou a infração.|Obrigatório|
||matricula|string(50)|número da matricula do aluno.|Obrigatório, Único|
||C
||
||||||### # 