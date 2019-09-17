Este sistema tem como intuito suportar toda a faculdade, desde acesso de professores para envio de notas, cadastramento de atividades avaliativas, como também acesso dos próprios alunos

# Gerenciador de Faculdade
As principais ações que uma faculdade realiza, desde cadastramento de novos alunos, cadastramento de professores, até validação de pagamentos, validação e aprovação de plano de aulas e ensino

### Nome Caso de Uso: gerenciador do portal de faculdade
_Descrição: Este sistema tem como intuito suportar toda a faculdade, desde acesso de professores para envio de notas, cadastramento de atividades avaliativas, como também acesso dos próprios alunos._
* **Os Atores** presentes neste caso de uso serão:
	- Administrador Geral: Tem como objetivo fornecer prioridades no sistema, administra-lo e liberar alguns acessos caso venha ser necessário. Tem como objetivo também cadastrar funcionários da faculdade, desde faxineiro até o professor, coordenador, etc;
	- Secretaria: Tem como objetivo cadastrar novos alunos, realizar atualizações em alunos já cadastrados;
	- Coordenador: Tem como objetivo cadastrar as matérias que é de sua responsabilidade, aprovar planos de aulas e planos de ensino e validar as atividades avaliativas;
	- Professor: Tem como objetivo realizar cadastro do plano de aula, atividades, e envio de notas, presença de alunos e o status de aprovado ou reprovado no final de cada semestre;
	- Aluno: O aluno tem um papel de realizar as atividades, abrir algumas solicitações (Chamados), baseados em sua necessidade, seu acesso ao sistema é um dos mais limitados.

## Pré-Condições: 
Para realizar qualquer ação interna no sistema o usuário primeiro precisa estar logado no mesmo, e em segundo ter a permissão para realizar a ação que deseja realizar dentro do sistema. Ex: Se um aluno quiser lançar uma nota, ou mudar sua presença não conseguirá, pois não terá permissão para isso.

## Pós-Condições: 
Após logar no sistema o usuário precisa ter as permissões necessárias para realizar as ações que necessita. Caso não tenha deverá contatar o administrador do sistema para maiores esclarecimentos.

## Requisitos Não Funcionais:
 O sistema precisará de um processamento rápido e em tempo real para atualizações e inserção de novos dados. O sistema também precisará aguentar uma alta taxa de tráfico durante dias como divulgação de notas, lançamento de atividades, o mesmo precisará performar de maneira excelente para evitar constrangimentos aos usuários e atrasos em prazos. Além do mais será um sistema multi-plataformas que poderá ser acessado por qualquer aparelho.



