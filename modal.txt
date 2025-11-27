document.addEventListener("DOMContentLoaded", () => {

    const modal = document.getElementById("tutorial-modal");
    const title = document.getElementById("modal-title");
    const steps = document.getElementById("modal-steps");
    const video = document.getElementById("modal-video");

    /* ================================
       TUTORIAIS COMPLETOS – DEFINITIVOS
    ================================= */
    const tutorials = {

        /* =======================
           HOLERITE ONLINE
        ======================== */
        holerite: {
            title: "Holerite Online",
            steps: `
            <ul>
                <li>Primeiro baixe o aplicativo no seu celular;</li>
                <li>Em seguida abra o mesmo e entre com seu CPF;</li>
                <li>Abra seu Gmail pessoal e procure por “holeriteonline”;</li>
                <li>Selecione a mensagem, copie a senha e cole no app;</li>
                <li>Crie uma nova senha e entre novamente;</li>
                <li>Caso dê erro ou não receba e-mail, fale com People Chat;</li>
                <li>Agora seu Holerite está liberado no Meli e na sua residência.</li>
            </ul>
            `,
            video: "https://drive.google.com/file/d/1KzzFnVCcPtYXONhBAOxB7AZXuL5fBkiJ/preview"
        },


        /* =======================
           MYAHGORA
        ======================== */
        myahgora: {
            title: "MyAhgora",
            steps: `
            <ul>
                <li>Baixe o aplicativo MyAhgora no seu celular;</li>
                <li>Acesse SEMPRE via SSO;</li>
                <li>Entre com seu e-mail corporativo do Meli;</li>
                <li>Se aparecer dois códigos, selecione: <strong>a382748</strong>;</li>
                <li>Na rede Meli-guest, entre com seu usuário e senha;</li>
                <li>Para usar em casa, instale o Google Authenticator;</li>
                <li>No quiosque: “Gestionar meu usuário” → “Reset MFA (VPN)”;</li>
                <li>Insira seu CPF, selecione seu gestor ou “Nenhuma das opções”;</li>
                <li>No MyAhgora, ao aparecer o QR Code, clique “Trouble scanning”;</li>
                <li>Copie a chave exibida;</li>
                <li>No Authenticator → Inserir chave → Cole a chave;</li>
                <li>Use o código gerado para validar;</li>
                <li>Se aparecer erro, feche e abra o app novamente.</li>
            </ul>
            `,
            video: "https://drive.google.com/file/d/1pSNIlDMaWqd52QjI0nZT-nKycKkQv4XW/preview"
        },


        /* =======================
           SUCCESSFACTORS
        ======================== */
        successfactors: {
            title: "SuccessFactors",
            steps: `
            <ul>
                <li>Baixe o aplicativo SAP SuccessFactors;</li>
                <li>Clique em “Get Started”;</li>
                <li>Selecione “Ativar com ID da empresa”;</li>
                <li>Digite o ID da empresa: <strong>MercadoP</strong>;</li>
                <li>Use a rede Meli-guest para fazer login;</li>
                <li>Pronto! Agora você tem acesso ao SuccessFactors.</li>
            </ul>
            `,
            video: "https://drive.google.com/file/d/1C2J2G4zFtBv5dFGY1jg0Mvc_M39e-yD3/preview"
        },


        /* =======================
           GOOGLE CHAT
        ======================== */
        googchat: {
            title: "Google Chat",
            steps: `
            <ul>
                <li>Baixe o Google Chat na loja do seu celular;</li>
                <li>Abra e clique na sua foto (canto superior direito);</li>
                <li>Selecione “Adicionar outra conta”;</li>
                <li>Se pedir verificação, clique em “Tentar de outro jeito”;</li>
                <li>Escolha “Código alternativo de 8 dígitos”;</li>
                <li>Vá até o quiosque e gere o Código GSuite;</li>
                <li>Digite o código no app e clique em “Próximo”;</li>
                <li>Agora seu Google Chat está liberado no Meli e em casa.</li>
            </ul>
            `,
            video: "https://drive.google.com/file/d/1lTtNd1REVi-Jvqe1fem_flJZ8vvzU5ul/preview"
        },


        /* =======================
           AUTHENTICATOR
        ======================== */
        authenticator: {
            title: "Google Authenticator",
            steps: `
            <ul>
                <li>Baixe o Google Authenticator;</li>
                <li>Entre com seu e-mail PESSOAL;</li>
                <li>Abra sua conta Google → aba “Segurança”;</li>
                <li>Selecione “Google Authenticator” → “Configurar autenticador”;</li>
                <li>Clique em “Não consegue ler o código?”;</li>
                <li>Copie a chave exibida;</li>
                <li>No app Authenticator → Inserir chave → Cole a chave;</li>
                <li>Digite o código gerado e clique em “Verificar”.</li>
            </ul>
            `,
            video: "https://drive.google.com/file/d/1yBNYi2yi70JUNbJnKoxRgwaPjDhfNJTx/preview"
        }

    };

    /* ================================
       ABRIR O MODAL
    ================================= */
    document.querySelectorAll(".tutorial-open").forEach(btn => {
        btn.addEventListener("click", () => {
            const app = btn.dataset.app;
            const data = tutorials[app];

            title.innerHTML = data.title;
            steps.innerHTML = data.steps;
            video.innerHTML = `<iframe src="${data.video}" allow="autoplay"></iframe>`;

            modal.style.display = "flex";
        });
    });

    /* ================================
       FECHAR O MODAL (BOTÃO)
    ================================= */
    document.querySelectorAll(".close-btn").forEach(btn => {
        btn.addEventListener("click", () => {
            modal.style.display = "none";
            video.innerHTML = "";
        });
    });

});
