1. Requisitos Funcionais (RF)
Os Requisitos Funcionais definem o que o sistema deve fazer.

1.1.	Gerenciamento de Usuários e Perfil

RF01: O sistema deve permitir o cadastro de dois tipos de usuário: Empresa (Contratante) e Freelancer (Prestador de Serviço).

RF02: O sistema deve permitir que ambos os usuários realizem login e logout seguros.

RF03: O sistema deve permitir que o Freelancer e a empresa crie e edite um perfil completo com: foto, resumo, habilidades, localização, taxas de serviço e portfólio.

RF04: O sistema deve permitir que a Empresa crie e edite um perfil com: informações corporativas e área de atuação.

1.2. Reconhecimento Facial(Cadastro Biométrico)

RF05: O sistema deve processar a imagem e extrair características biométricas únicas do rosto.

RF06: O sistema deve armazenar os dados biométricos de forma segura (criptografada) no banco de dados.

RF07: O sistema deve validar automaticamente a qualidade da imagem (iluminação, nitidez, posicionamento do rosto).
RF08: O sistema deve capturar uma ou mais imagens do rosto do usuário por meio de câmera integrada ou externa.

RF09: O sistema deve permitir a exclusão dos dados biométricos conforme solicitação ou exclusão de conta.



1.3 Autenticação e Uso do Reconhecimento Facial

RF10: O sistema deve permitir login utilizando reconhecimento facial.

RF11: O sistema deve comparar a imagem capturada com os dados biométricos armazenados.

RF12: O sistema deve autenticar o usuário somente em caso de correspondência válida.

RF13: O sistema deve impedir autenticação em caso de tentativa de fraude (foto, vídeo, etc.).

RF14: O sistema deve registrar tentativas de autenticação (sucesso e falha).

RF15: O sistema deve permitir múltiplas tentativas em caso de falha no reconhecimento.

1.4. Gerenciamento de Vagas e Candidaturas

RF16: O sistema deve permitir que a Empresa publique vagas com título, descrição, local, categoria, remuneração e duração.

 RF17: O sistema deve permitir que a Empresa edite ou encerre vagas.

 RF18: O sistema deve permitir que o Freelancer visualize vagas abertas.

 RF19: O sistema deve permitir candidatura com envio de apresentação.

 RF20: O sistema deve permitir que a Empresa gerencie candidaturas (aceitar/rejeitar).


1.5. Busca e Comunicação

RF21: O sistema deve permitir busca de vagas por palavra-chave, localização e categoria.

RF22: O sistema deve permitir busca de freelancers por habilidade, categoria e localização.

RF23: O sistema deve disponibilizar chat interno após aceite da candidatura.

1.6. Finalização e Avaliação

RF24: O sistema deve permitir alteração de status do serviço (Aceito, Em andamento, Concluído, Cancelado).

RF25: O sistema deve permitir avaliação mútua após conclusão do serviço.


REQUISITOS NÃO-FUNCIONAIS


RNF01: A interface deve ser responsiva e otimizada para dispositivos móveis.

RNF02: O tempo de resposta das buscas deve ser inferior a 3 segundos.

RNF03: Os dados devem ser protegidos com criptografia e uso de HTTPS.

RNF04: O sistema deve oferecer autenticação em dois fatores (2FA).

RNF05: O sistema deve ter disponibilidade mínima de 99,9%.

RNF06: O sistema deve suportar até 50.000 usuários ativos.

RNF07: O sistema deve estar em conformidade com a LGPD.




REGRAS DE NEGÓCIO

RN01: Um Freelancer só pode se candidatar se tiver pelo menos 80% do perfil preenchido.

RN02: Empresas devem validar CNPJ antes de publicar vagas.

RN03: O chat só será liberado após aceite da candidatura.

RN04: A avaliação só será permitida após o status "Concluído".

RN05: Vagas expiram automaticamente após 30 dias.
