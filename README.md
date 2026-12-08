# floresta-atualizacoes

Pacotes de atualização automática do jogo **Floresta dos Encantados**.

Ao abrir, o APK lê `versao.json`. Se `versao` for maior que a instalada (e o `motor` for o mesmo),
baixa o `.pck` indicado e carrega por cima do jogo, sem precisar instalar outro APK.
Mudanças no motor Godot ou nas permissões do Android ainda exigem um APK novo.
