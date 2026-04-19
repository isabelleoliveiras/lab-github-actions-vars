1. Por que a Secret aparece no log como ** e a variável aparece normalmente?

Porque valores salvos como "Secrets" são mascarados nos logs para que as senhas não sejam expostas.

2. O Job deploy_app consegue ler a variável BUILD_VERSION criada no Job build_app? Por quê?

Não, porque as variáveis definidas dentro de um job específico ficam disponíveis para todos dentro daquele job mas invisíveis para outros jobs.
