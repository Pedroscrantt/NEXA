<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NEXA — Conectando quem cria com quem vende</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>

    <style>
        :root {
            --bg-dark: #08090D;
            --bg-card: #10121A;
            --bg-card-hover: #161924;
            --bg-input: #171A24;
            --primary: #6366F1;
            --primary-hover: #5558E8;
            --primary-glow: rgba(99, 102, 241, 0.25);
            --accent: #10B981;
            --accent-glow: rgba(16, 185, 129, 0.2);
            --warn: #F59E0B;
            --danger: #EF4444;
            --text-main: #F5F7FA;
            --text-muted: #9CA3AF;
            --border: rgba(255, 255, 255, 0.08);
            --radius-lg: 16px;
            --radius-md: 12px;
            --radius-sm: 8px;
            --transition: all 0.2s ease;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            -webkit-font-smoothing: antialiased;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #030406;
            color: var(--text-main);
        }

        body { display: flex; justify-content: center; align-items: center; }

        .app-viewport {
            width: 100%;
            height: 100%;
            max-width: 480px;
            background-color: var(--bg-dark);
            display: flex;
            flex-direction: column;
            position: relative;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.8);
            overflow: hidden;
        }

        header {
            height: 60px;
            border-bottom: 1px solid var(--border);
            background: rgba(16, 18, 26, 0.95);
            backdrop-filter: blur(12px);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 16px;
            flex-shrink: 0;
            z-index: 100;
        }

        .logo {
            font-size: 1.1rem;
            font-weight: 800;
            letter-spacing: 1.2px;
            display: flex;
            align-items: center;
            gap: 8px;
            color: var(--text-main);
            text-decoration: none;
        }

        .logo-icon {
            width: 28px;
            height: 28px;
            background: rgba(99, 102, 241, 0.12);
            border: 1px solid rgba(99, 102, 241, 0.3);
            border-radius: var(--radius-sm);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
        }

        .badge-app {
            background: rgba(99, 102, 241, 0.15);
            color: var(--primary);
            border: 1px solid rgba(99, 102, 241, 0.3);
            font-size: 0.72rem;
            font-weight: 700;
            padding: 5px 10px;
            border-radius: 50px;
            cursor: pointer;
        }

        .app-content {
            flex: 1;
            overflow-y: auto;
            padding: 16px;
            padding-bottom: 88px;
            -webkit-overflow-scrolling: touch;
        }

        .tab-panel { display: none; animation: fadeIn 0.25s ease-in-out; }
        .tab-panel.active { display: block; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .ambient-glow {
            position: absolute;
            top: -50px;
            left: 50%;
            transform: translateX(-50%);
            width: 300px;
            height: 200px;
            background: radial-gradient(circle, rgba(99, 102, 241, 0.2) 0%, rgba(8, 9, 13, 0) 70%);
            pointer-events: none;
            z-index: 0;
        }

        h1 { font-size: 1.75rem; font-weight: 800; line-height: 1.25; margin-bottom: 12px; }
        h2 { font-size: 1.3rem; font-weight: 800; line-height: 1.3; margin-bottom: 12px; }
        h3 { font-size: 1.02rem; font-weight: 700; }

        .gradient-text {
            background: linear-gradient(135deg, #818CF8 0%, #C084FC 50%, #6366F1 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .section-tag {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            color: var(--primary);
            font-size: 0.7rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 8px;
        }

        .section-tag::before {
            content: '';
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--primary);
        }

        .attribution-bar {
            background: rgba(99, 102, 241, 0.1);
            border: 1px solid rgba(99, 102, 241, 0.25);
            padding: 10px 14px;
            border-radius: var(--radius-md);
            font-size: 0.8rem;
            color: var(--text-main);
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 16px;
        }

        .attribution-bar strong { color: var(--accent); }

        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            width: 100%;
            min-height: 46px;
            padding: 10px 14px;
            border-radius: var(--radius-md);
            font-weight: 600;
            font-size: 0.88rem;
            cursor: pointer;
            border: 1px solid transparent;
            transition: var(--transition);
            text-decoration: none;
        }

        .btn:active { transform: scale(0.97); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; }
        .btn-sm { min-height: 36px; padding: 6px 12px; font-size: 0.78rem; border-radius: var(--radius-sm); }

        .btn-primary { background: var(--primary); color: #FFFFFF; box-shadow: 0 4px 15px var(--primary-glow); }
        .btn-secondary { background: rgba(255, 255, 255, 0.05); color: var(--text-main); border-color: var(--border); }
        .btn-accent { background: var(--accent); color: #042F1A; font-weight: 700; }
        .btn-danger { background: rgba(239, 68, 68, 0.15); color: var(--danger); border-color: rgba(239, 68, 68, 0.3); }

        .hero { text-align: center; padding: 10px 0 20px; }
        .hero p.hero-desc { font-size: 0.9rem; color: var(--text-muted); margin-bottom: 20px; }

        .ecosystem-container {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            padding: 20px 14px;
            margin-top: 16px;
        }

        .eco-grid { display: flex; flex-direction: column; align-items: center; gap: 10px; }
        .eco-node {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            padding: 8px 14px;
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.78rem;
            font-weight: 600;
            width: 100%;
            justify-content: center;
        }

        .eco-node.nexa-core { border-color: var(--primary); background: rgba(99, 102, 241, 0.12); color: #FFFFFF; }
        .eco-connector { width: 2px; height: 14px; background: var(--primary); }

        .card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            padding: 16px;
            margin-bottom: 14px;
        }

        .card p { font-size: 0.84rem; color: var(--text-muted); }

        .product-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            overflow: hidden;
            margin-bottom: 16px;
        }

        .product-image {
            height: 150px;
            background: var(--bg-input);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            border-bottom: 1px solid var(--border);
            overflow: hidden;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .type-badge {
            position: absolute; top: 10px; right: 10px;
            background: rgba(8, 9, 13, 0.85);
            border: 1px solid var(--border);
            padding: 3px 8px; border-radius: 50px;
            font-size: 0.68rem; font-weight: 600;
            z-index: 2;
        }

        .product-body { padding: 16px; }
        .product-title { font-size: 1rem; font-weight: 700; margin-bottom: 2px; }
        .product-creator { font-size: 0.78rem; color: var(--text-muted); margin-bottom: 12px; }

        .product-meta {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            padding: 10px; border-radius: var(--radius-md);
            display: grid; grid-template-columns: 1fr 1fr; gap: 8px;
            margin-bottom: 12px;
        }

        .meta-item span { display: block; font-size: 0.65rem; color: var(--text-muted); text-transform: uppercase; }
        .meta-item strong { font-size: 0.9rem; font-weight: 700; }
        .meta-item.commission strong { color: var(--accent); }
        .product-actions { display: flex; gap: 8px; }

        .dash-toggle {
            display: flex;
            background: var(--bg-card);
            padding: 3px; border-radius: var(--radius-md);
            border: 1px solid var(--border); margin-bottom: 16px;
            gap: 4px;
        }

        .toggle-btn {
            flex: 1; background: transparent; border: none;
            color: var(--text-muted); padding: 8px 6px;
            font-weight: 600; font-size: 0.75rem;
            border-radius: var(--radius-sm); cursor: pointer;
        }

        .toggle-btn.active { background: var(--primary); color: #FFFFFF; }

        .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 16px; }
        .stat-card {
            background: var(--bg-dark); border: 1px solid var(--border);
            padding: 12px; border-radius: var(--radius-md);
        }
        .stat-card span { font-size: 0.7rem; color: var(--text-muted); }
        .stat-card h3 { font-size: 1.1rem; font-weight: 800; margin-top: 4px; }

        .link-tool-box {
            background: var(--bg-dark); border: 1px solid var(--border);
            padding: 12px; border-radius: var(--radius-md); margin-top: 10px;
        }
        .link-tool-box code {
            display: block; color: var(--primary); font-family: monospace;
            font-size: 0.75rem; word-break: break-all; margin-bottom: 8px;
        }

        .order-row, .addr-row {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 12px;
            margin-top: 10px;
        }

        .pill {
            display: inline-block;
            font-size: 0.65rem;
            font-weight: 700;
            padding: 2px 8px;
            border-radius: 50px;
            text-transform: uppercase;
        }
        .pill-warn { background: rgba(245, 158, 11, 0.15); color: var(--warn); }
        .pill-ok { background: rgba(16, 185, 129, 0.15); color: var(--accent); }
        .pill-info { background: rgba(99, 102, 241, 0.15); color: var(--primary); }
        .pill-bad { background: rgba(239, 68, 68, 0.15); color: var(--danger); }

        /* Modal */
        .modal {
            display: none; position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.85); backdrop-filter: blur(8px);
            z-index: 200; align-items: flex-end; justify-content: center;
        }
        .modal.active { display: flex; }

        .modal-content {
            background: var(--bg-card);
            border-top: 1px solid var(--border);
            border-radius: var(--radius-lg) var(--radius-lg) 0 0;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            padding: 24px 20px 32px;
            position: relative;
            animation: slideUp 0.25s ease-out;
        }

        @keyframes slideUp {
            from { transform: translateY(100%); }
            to { transform: translateY(0); }
        }

        .close-modal {
            position: absolute; top: 16px; right: 16px;
            background: transparent; border: none; color: var(--text-muted); cursor: pointer;
        }

        .form-group { margin-bottom: 12px; }
        .form-group label { display: block; font-size: 0.76rem; font-weight: 600; margin-bottom: 5px; color: var(--text-muted); }
        .form-group input, .form-group select {
            width: 100%; height: 44px; padding: 0 12px;
            background: var(--bg-input); border: 1px solid var(--border);
            border-radius: var(--radius-sm); color: #FFFFFF; font-size: 0.86rem; outline: none;
        }
        .form-group input[type="file"] { padding: 10px; height: auto; }
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

        .toast {
            position: absolute; top: 70px; left: 16px; right: 16px;
            background: var(--bg-card); border: 1px solid var(--accent);
            color: var(--text-main); padding: 12px; border-radius: var(--radius-md);
            font-weight: 600; font-size: 0.8rem; text-align: center;
            display: none; z-index: 300; box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }

        .bottom-nav {
            position: absolute; bottom: 0; left: 0; right: 0;
            height: 64px; background: rgba(16, 18, 26, 0.95);
            backdrop-filter: blur(12px); border-top: 1px solid var(--border);
            display: flex; justify-content: space-around; align-items: center;
            z-index: 100;
        }

        .nav-item {
            background: none; border: none; flex: 1; height: 100%;
            display: flex; flex-direction: column; align-items: center;
            justify-content: center; gap: 4px; color: var(--text-muted);
            cursor: pointer; transition: var(--transition);
        }
        .nav-item.active { color: var(--primary); }
        .nav-item i { width: 20px; height: 20px; }
        .nav-item span { font-size: 0.66rem; font-weight: 600; }

        .form-msg { font-size: 0.78rem; color: var(--danger); min-height: 1.1em; margin-top: 6px; }
        .empty-note { text-align: center; color: var(--text-muted); font-size: 0.84rem; padding: 24px 12px; border: 1px dashed var(--border); border-radius: var(--radius-lg); }
        .link-btn { background: none; border: none; color: var(--primary); font-weight: 600; font-size: 0.8rem; cursor: pointer; margin-top: 10px; width: 100%; padding: 8px; }
    </style>
</head>
<body>

    <div class="app-viewport">
        <div class="ambient-glow"></div>

        <header>
            <a href="#" class="logo" onclick="switchTab('inicio')">
                <div class="logo-icon"><i data-lucide="layers"></i></div>
                NEXA
            </a>
            <div style="display:flex; align-items:center; gap:8px;">
                <span id="adminBadge" class="pill pill-info" style="display:none;">ADMIN</span>
                <button class="badge-app" id="authBtn" onclick="authBtnClick()">Entrar</button>
            </div>
        </header>

        <div class="toast" id="toast">Ação realizada com sucesso!</div>

        <main class="app-content">

            <!-- Banner de Indicação -->
            <div id="attributionBanner" style="display: none;">
                <div class="attribution-bar">
                    <i data-lucide="link" style="color: var(--primary); width:16px;"></i>
                    <span>Indicação de: <strong id="vendorCode">NEXA</strong></span>
                </div>
            </div>

            <!-- TAB: INÍCIO -->
            <section id="tab-inicio" class="tab-panel active">
                <div class="hero">
                    <div class="section-tag">Infraestrutura de Conexão</div>
                    <h1>Você cria. Alguém vende.<br><span class="gradient-text">A NEXA conecta.</span></h1>
                    <p class="hero-desc">Cadastre seus produtos e encontre pessoas prontas para vendê-los por você.</p>

                    <div style="display: flex; flex-direction: column; gap: 10px;">
                        <button class="btn btn-primary" onclick="switchTab('catalogo')"><i data-lucide="shopping-bag"></i> Explorar Catálogo</button>
                        <button class="btn btn-secondary" onclick="openAuth('signup')"><i data-lucide="user-plus"></i> Criar conta grátis</button>
                    </div>

                    <div class="ecosystem-container">
                        <div class="eco-grid">
                            <div class="eco-node"><i data-lucide="package" style="color: var(--primary); width:14px;"></i> CRIADOR</div>
                            <div class="eco-connector"></div>
                            <div class="eco-node nexa-core"><i data-lucide="layers" style="width:14px;"></i> PLATAFORMA NEXA</div>
                            <div class="eco-connector"></div>
                            <div class="eco-node"><i data-lucide="users" style="color: var(--accent); width:14px;"></i> VENDEDORES</div>
                            <div class="eco-connector"></div>
                            <div class="eco-node"><i data-lucide="shopping-cart" style="width:14px;"></i> CLIENTE FINAL</div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- TAB: CATÁLOGO -->
            <section id="tab-catalogo" class="tab-panel">
                <div style="margin-bottom: 16px;">
                    <div class="section-tag">Oportunidades</div>
                    <h2>Catálogo de Produtos</h2>
                    <p style="color: var(--text-muted); font-size: 0.85rem;">Escolha um produto para vender ou comprar diretamente.</p>
                </div>

                <button class="btn btn-secondary" style="margin-bottom: 16px;" onclick="openProduct()"><i data-lucide="plus"></i> Cadastrar meu produto</button>
                <div id="productGrid"></div>
            </section>

            <!-- TAB: PAINÉIS -->
            <section id="tab-paineis" class="tab-panel">
                <div style="margin-bottom: 16px;">
                    <div class="section-tag">Operação & Finanças</div>
                    <h2>Painéis de Controle</h2>
                </div>

                <div class="dash-toggle">
                    <button class="toggle-btn active" id="btnDashCriador" onclick="switchDashView('criador')">Criador</button>
                    <button class="toggle-btn" id="btnDashVendedor" onclick="switchDashView('vendedor')">Vendedor</button>
                    <button class="toggle-btn" id="btnDashAdmin" style="display:none;" onclick="switchDashView('admin')">Admin</button>
                </div>

                <div id="panelGate" class="card" style="display: none;">
                    <h3>Entre para ver seus painéis</h3>
                    <p style="margin: 6px 0 12px;">Vendas, comissões, entregas e seu link aparecem aqui após o login.</p>
                    <button class="btn btn-primary" onclick="openAuth('login')">Entrar ou criar conta</button>
                </div>

                <!-- VISÃO CRIADOR -->
                <div id="panelCriador">
                    <div class="stats-grid">
                        <div class="stat-card"><span>Faturamento Bruto</span><h3 id="sCrFat">R$ 0,00</h3></div>
                        <div class="stat-card"><span>Seu Líquido</span><h3 id="sCrLiq" style="color: var(--accent);">R$ 0,00</h3></div>
                        <div class="stat-card"><span>Taxa NEXA + Comissões</span><h3 id="sCrTax">R$ 0,00</h3></div>
                        <div class="stat-card"><span>A Enviar</span><h3 id="sCrEnv">0 pedidos</h3></div>
                    </div>
                    <div class="card">
                        <h3>Pedidos & Entregas</h3>
                        <p style="margin-top:4px;">Confirme a entrega usando o código de 6 dígitos do cliente.</p>
                        <div id="creatorOrdersList"><p style="margin-top:8px;">Nenhum pedido ainda.</p></div>
                    </div>
                </div>

                <!-- VISÃO VENDEDOR -->
                <div id="panelVendedor" style="display: none;">
                    <div class="stats-grid">
                        <div class="stat-card"><span>Cliques</span><h3 id="sVeCli">0</h3></div>
                        <div class="stat-card"><span>Conversão</span><h3 id="sVeConv">—</h3></div>
                        <div class="stat-card"><span>Vendas</span><h3 id="sVeVen">0</h3></div>
                        <div class="stat-card"><span>Sua Comissão</span><h3 id="sVeCom" style="color: var(--accent);">R$ 0,00</h3></div>
                    </div>
                    <div class="card">
                        <h3>Seu link de divulgação</h3>
                        <div class="link-tool-box">
                            <code id="myLink">Entre para ver seu link</code>
                            <button class="btn btn-secondary" onclick="copyVendorLink()"><i data-lucide="copy" style="width: 14px;"></i> Copiar link</button>
                        </div>
                    </div>
                </div>

                <!-- VISÃO ADMIN -->
                <div id="panelAdmin" style="display: none;">
                    <div class="stats-grid">
                        <div class="stat-card"><span>GMV Plataforma</span><h3 id="sAdGmv">R$ 0,00</h3></div>
                        <div class="stat-card"><span>Lucro NEXA</span><h3 id="sAdFee" style="color: var(--accent);">R$ 0,00</h3></div>
                        <div class="stat-card"><span>Total Pedidos</span><h3 id="sAdOrd">0</h3></div>
                        <div class="stat-card"><span>Taxa Atual</span><h3 id="sAdPct">5%</h3></div>
                    </div>

                    <div class="card">
                        <h3>Taxa da Plataforma (%)</h3>
                        <div style="display:flex; gap:8px; margin-top:10px;">
                            <input type="number" id="adminFeeInput" step="0.1" min="0" max="50" style="flex:1; height:40px; background:var(--bg-input); border:1px solid var(--border); border-radius:8px; color:#fff; padding:0 10px;">
                            <button class="btn btn-primary btn-sm" style="width:auto;" onclick="savePlatformFee()">Salvar</button>
                        </div>
                    </div>

                    <div class="card">
                        <h3>Moderação de Produtos</h3>
                        <div id="adminProductsList"></div>
                    </div>

                    <div class="card">
                        <h3>Últimos Pedidos Globais</h3>
                        <div id="adminOrdersList"></div>
                    </div>
                </div>
            </section>

            <!-- TAB: PERFIL -->
            <section id="tab-perfil" class="tab-panel">
                <div style="margin-bottom: 16px;">
                    <div class="section-tag">Minha Conta</div>
                    <h2>Perfil & Endereços</h2>
                </div>

                <div id="profileGate" class="card" style="display:none;">
                    <h3>Você não está logado</h3>
                    <p style="margin:6px 0 12px;">Entre para configurar seu perfil, chave PIX e endereços de entrega.</p>
                    <button class="btn btn-primary" onclick="openAuth('login')">Entrar</button>
                </div>

                <div id="profileContent" style="display:none;">
                    <div class="card">
                        <h3>Dados Pessoais & Recebimento</h3>
                        <form onsubmit="saveProfile(event)" style="margin-top:12px;">
                            <div class="form-group">
                                <label>Nome de exibição</label>
                                <input type="text" id="profName" required maxlength="60">
                            </div>
                            <div class="form-group">
                                <label>Seu Código de Vendedor</label>
                                <input type="text" id="profCode" disabled style="opacity:0.7;">
                            </div>
                            <div class="form-group">
                                <label>Chave PIX (privada — só você vê)</label>
                                <input type="text" id="profPix" maxlength="120" placeholder="CPF, e-mail, telefone ou chave aleatória">
                            </div>
                            <button type="submit" class="btn btn-primary">Salvar Perfil</button>
                        </form>
                    </div>

                    <div class="card">
                        <div style="display:flex; justify-content:space-between; align-items:center;">
                            <h3>Meus Endereços</h3>
                            <button class="btn btn-secondary btn-sm" style="width:auto;" onclick="openAddressModal()">+ Novo</button>
                        </div>
                        <div id="addressesList" style="margin-top:8px;"></div>
                    </div>

                    <div class="card">
                        <h3>Minhas Compras (Códigos de Entrega)</h3>
                        <p style="margin-top:4px;">Informe o código de 6 dígitos ao receber seu pedido.</p>
                        <div id="myPurchasesList" style="margin-top:8px;"></div>
                    </div>
                </div>
            </section>

        </main>

        <!-- Bottom Navigation Bar -->
        <nav class="bottom-nav">
            <button class="nav-item active" data-tab="inicio" onclick="switchTab('inicio')">
                <i data-lucide="home"></i>
                <span>Início</span>
            </button>
            <button class="nav-item" data-tab="catalogo" onclick="switchTab('catalogo')">
                <i data-lucide="shopping-bag"></i>
                <span>Catálogo</span>
            </button>
            <button class="nav-item" data-tab="paineis" onclick="switchTab('paineis')">
                <i data-lucide="bar-chart-2"></i>
                <span>Painéis</span>
            </button>
            <button class="nav-item" data-tab="perfil" onclick="switchTab('perfil')">
                <i data-lucide="user"></i>
                <span>Perfil</span>
            </button>
        </nav>

        <!-- Modal Checkout -->
        <div class="modal" id="checkoutModal">
            <div class="modal-content">
                <button class="close-modal" onclick="closeModal()"><i data-lucide="x"></i></button>
                <h3 id="modalProductTitle">Comprar Produto</h3>
                <p id="modalVendorInfo" style="font-size: 0.78rem; color: var(--accent); margin-bottom: 14px; font-weight: 500;"></p>

                <form id="checkoutForm" onsubmit="processOrder(event)">
                    <div class="form-group">
                        <label>Seu Nome Completo</label>
                        <input type="text" id="custName" required placeholder="Ex: Maria Silva">
                    </div>

                    <div class="form-group" id="savedAddrPickerGroup" style="display:none;">
                        <label>Usar endereço salvo</label>
                        <select id="savedAddrSelect" onchange="fillCheckoutAddress()"></select>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>CEP</label>
                            <input type="text" id="chkCep" required placeholder="00000-000" maxlength="9">
                        </div>
                        <div class="form-group">
                            <label>Número</label>
                            <input type="text" id="chkNum" required placeholder="123">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Rua / Avenida</label>
                        <input type="text" id="chkStreet" required placeholder="Rua das Flores">
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Bairro</label>
                            <input type="text" id="chkNeigh" required placeholder="Centro">
                        </div>
                        <div class="form-group">
                            <label>Cidade / UF</label>
                            <input type="text" id="chkCity" required placeholder="Porto Seguro - BA">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Valor Total</label>
                        <input type="text" id="modalProductPrice" disabled style="opacity:0.7;">
                    </div>
                    <button type="submit" class="btn btn-accent" style="margin-top: 8px;">Finalizar Pedido</button>
                </form>
            </div>
        </div>

        <!-- Modal Novo Endereço -->
        <div class="modal" id="addressModal">
            <div class="modal-content">
                <button class="close-modal" onclick="closeModal('addressModal')"><i data-lucide="x"></i></button>
                <h3>Novo Endereço</h3>
                <form onsubmit="saveAddress(event)" style="margin-top:12px;">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Apelido</label>
                            <input type="text" id="addrLabel" required value="Casa" maxlength="30">
                        </div>
                        <div class="form-group">
                            <label>CEP</label>
                            <input type="text" id="addrCep" required maxlength="9" placeholder="00000-000">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Rua</label>
                        <input type="text" id="addrStreet" required maxlength="100">
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Número</label>
                            <input type="text" id="addrNum" required maxlength="20">
                        </div>
                        <div class="form-group">
                            <label>Bairro</label>
                            <input type="text" id="addrNeigh" required maxlength="60">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Cidade / UF</label>
                        <input type="text" id="addrCity" required maxlength="60" placeholder="Porto Seguro - BA">
                    </div>
                    <button type="submit" class="btn btn-accent">Salvar Endereço</button>
                </form>
            </div>
        </div>

        <!-- Modal Conta -->
        <div class="modal" id="authModal">
            <div class="modal-content">
                <button class="close-modal" onclick="closeModal('authModal')" aria-label="Fechar"><i data-lucide="x"></i></button>
                <h3 id="authTitle">Entrar</h3>
                <p style="font-size: 0.78rem; color: var(--text-muted); margin-bottom: 16px;">Uma conta serve para cadastrar produtos, vender e comprar.</p>
                <form id="authForm" onsubmit="submitAuth(event)">
                    <div class="form-group" id="authNameGroup" style="display: none;">
                        <label>Seu nome</label>
                        <input type="text" id="authName" maxlength="60" placeholder="Ex: Pedro Lima" autocomplete="name">
                    </div>
                    <div class="form-group">
                        <label>E-mail</label>
                        <input type="email" id="authEmail" required autocomplete="email">
                    </div>
                    <div class="form-group">
                        <label>Senha</label>
                        <input type="password" id="authPass" required minlength="8" autocomplete="current-password" placeholder="Mínimo de 8 caracteres">
                    </div>
                    <div class="form-msg" id="authMsg" role="alert"></div>
                    <button type="submit" class="btn btn-accent" id="authSubmit" style="margin-top: 10px;">Entrar</button>
                </form>
                <button class="link-btn" id="authSwitch" onclick="setAuthMode(authMode === 'login' ? 'signup' : 'login')">Criar uma conta</button>
            </div>
        </div>

        <!-- Modal Produto -->
        <div class="modal" id="productModal">
            <div class="modal-content">
                <button class="close-modal" onclick="closeModal('productModal')" aria-label="Fechar"><i data-lucide="x"></i></button>
                <h3>Cadastrar produto</h3>
                <p style="font-size: 0.78rem; color: var(--text-muted); margin-bottom: 14px;">Defina foto, preço e comissão do vendedor (taxa NEXA: <span id="feeHint">5%</span>).</p>
                <form onsubmit="submitProduct(event)">
                    <div class="form-group">
                        <label>Foto do produto (JPG, PNG ou WebP até 2MB)</label>
                        <input type="file" id="pImage" accept="image/jpeg,image/png,image/webp">
                    </div>
                    <div class="form-group">
                        <label>Nome do produto</label>
                        <input type="text" id="pTitle" required minlength="3" maxlength="80" placeholder="Ex: Máquina QIRUI">
                    </div>
                    <div class="form-group">
                        <label>Tipo</label>
                        <select id="pType"><option>Físico</option><option>Digital</option></select>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Preço (R$)</label>
                            <input type="number" id="pPrice" required min="1" step="0.01" inputmode="decimal">
                        </div>
                        <div class="form-group">
                            <label>Comissão Vendedor (R$)</label>
                            <input type="number" id="pComm" required min="0" step="0.01" inputmode="decimal">
                        </div>
                    </div>
                    <div class="form-msg" id="prodMsg" role="alert"></div>
                    <button type="submit" class="btn btn-accent" id="prodSubmitBtn" style="margin-top: 10px;">Publicar produto</button>
                </form>
            </div>
        </div>

    </div>

    <script>
        // ===== CONFIGURAÇÃO =====
        const SUPABASE_URL = 'https://eqqpcqfomrgsbydnmfhu.supabase.co';
        const SUPABASE_ANON_KEY = 'sb_publishable_8WN2_cqff5fPpRgndGkM_Q_OQxVSYHF';

        const sb = (SUPABASE_URL.startsWith('http') && window.supabase)
            ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

        const REF_KEY = 'nexa_ref';
        const REF_DAYS = 30;
        const ORD_COLS = 'id, product_title, price, commission, platform_fee, creator_net, status, payment_status, customer_name, address, created_at';
        let products = [], myAddresses = [], me = null, profile = null, selectedProduct = null, authMode = 'login', platformFeePct = 5;

        const $ = id => document.getElementById(id);
        const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
        const brl = n => Number(n || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
        const sum = (arr, k) => arr.reduce((t, o) => t + Number(o[k] || 0), 0);

        // ===== INDICAÇÃO =====
        function getRef() {
            try {
                const r = JSON.parse(localStorage.getItem(REF_KEY) || 'null');
                if (r && r.exp > Date.now()) return r.code;
                localStorage.removeItem(REF_KEY);
            } catch (e) {}
            return null;
        }

        function saveRef(code) {
            try { localStorage.setItem(REF_KEY, JSON.stringify({ code, exp: Date.now() + REF_DAYS * 864e5 })); } catch (e) {}
        }

        function showRef() {
            const c = getRef();
            $('attributionBanner').style.display = c ? 'block' : 'none';
            if (c) $('vendorCode').innerText = c;
        }

        function initRef() {
            const v = new URLSearchParams(location.search).get('v');
            if (v && /^[A-Za-z0-9]{4,12}$/.test(v)) {
                const code = v.toUpperCase();
                saveRef(code);
                let seen = false;
                try { seen = sessionStorage.getItem('nexa_click') === code; sessionStorage.setItem('nexa_click', code); } catch (e) {}
                if (sb && !seen) sb.rpc('track_click', { p_code: code });
            }
            showRef();
        }

        async function loadPlatformFee() {
            if (!sb) return;
            const { data } = await sb.from('platform_settings').select('fee_percent').eq('id', 1).maybeSingle();
            if (data) {
                platformFeePct = Number(data.fee_percent);
                $('feeHint').innerText = platformFeePct + '%';
            }
        }

        // ===== CATÁLOGO =====
        async function loadProducts() {
            const grid = $('productGrid');
            if (!sb) return;
            const { data, error } = await sb.from('products')
                .select('id, title, price, commission, type, image_url, profiles(name)')
                .eq('active', true).order('created_at', { ascending: false });
            if (error) {
                grid.innerHTML = '<div class="empty-note">Não foi possível carregar o catálogo.</div>';
                return;
            }
            products = data;
            if (!products.length) {
                grid.innerHTML = '<div class="empty-note">Nenhum produto ainda. Cadastre o primeiro.</div>';
                return;
            }
            grid.innerHTML = products.map(p => `
                <div class="product-card">
                    <div class="product-image">
                        <span class="type-badge">${esc(p.type)}</span>
                        ${p.image_url
                            ? `<img src="${esc(p.image_url)}" alt="${esc(p.title)}" loading="lazy">`
                            : `<i data-lucide="package" style="width:40px; height:40px; opacity:0.5;"></i>`}
                    </div>
                    <div class="product-body">
                        <div class="product-title">${esc(p.title)}</div>
                        <div class="product-creator">Por: ${esc(p.profiles && p.profiles.name)}</div>
                        <div class="product-meta">
                            <div class="meta-item"><span>Preço</span><strong>${brl(p.price)}</strong></div>
                            <div class="meta-item commission"><span>Comissão</span><strong>${brl(p.commission)}</strong></div>
                        </div>
                        <div class="product-actions">
                            <button class="btn btn-primary" style="flex: 1;" data-act="sell">Vender</button>
                            <button class="btn btn-secondary" style="flex: 1;" data-act="buy" data-id="${esc(p.id)}">Comprar</button>
                        </div>
                    </div>
                </div>`).join('');
            lucide.createIcons();
        }

        function openProduct() {
            if (!me) { openAuth('login'); showToast('Entre para cadastrar um produto'); return; }
            $('prodMsg').innerText = '';
            $('productModal').classList.add('active');
        }

        async function submitProduct(e) {
            e.preventDefault();
            const price = parseFloat($('pPrice').value);
            const commission = parseFloat($('pComm').value);
            const maxAllowed = price * (1 - platformFeePct / 100);
            if (!(commission < maxAllowed)) {
                $('prodMsg').innerText = `Comissão + taxa NEXA (${platformFeePct}%) precisa ser menor que o preço.`;
                return;
            }

            const btn = $('prodSubmitBtn');
            btn.disabled = true;
            btn.innerText = 'Publicando...';

            let imageUrl = null;
            const file = $('pImage').files[0];
            if (file) {
                if (file.size > 2 * 1024 * 1024) {
                    $('prodMsg').innerText = 'A foto deve ter no máximo 2MB.';
                    btn.disabled = false; btn.innerText = 'Publicar produto';
                    return;
                }
                const ext = (file.name.split('.').pop() || 'jpg').toLowerCase();
                const path = `${me.id}/${Date.now()}.${ext}`;
                const { error: upErr } = await sb.storage.from('product-images').upload(path, file);
                if (upErr) {
                    $('prodMsg').innerText = 'Erro ao subir foto: ' + upErr.message;
                    btn.disabled = false; btn.innerText = 'Publicar produto';
                    return;
                }
                const { data: pub } = sb.storage.from('product-images').getPublicUrl(path);
                imageUrl = pub.publicUrl;
            }

            const { error } = await sb.from('products').insert({
                title: $('pTitle').value.trim(),
                type: $('pType').value,
                price,
                commission,
                image_url: imageUrl
            });

            btn.disabled = false;
            btn.innerText = 'Publicar produto';

            if (error) { $('prodMsg').innerText = 'Erro ao publicar produto.'; return; }
            e.target.reset();
            closeModal('productModal');
            showToast('Produto publicado!');
            loadProducts();
        }

        // ===== CONTA & PERFIL =====
        function openAuth(mode = 'login') {
            setAuthMode(mode);
            $('authModal').classList.add('active');
        }

        function setAuthMode(m) {
            authMode = m;
            const s = m === 'signup';
            $('authTitle').innerText = s ? 'Criar conta' : 'Entrar';
            $('authSubmit').innerText = s ? 'Criar conta' : 'Entrar';
            $('authSwitch').innerText = s ? 'Já tenho conta' : 'Criar uma conta';
            $('authNameGroup').style.display = s ? 'block' : 'none';
            $('authName').required = s;
            $('authPass').autocomplete = s ? 'new-password' : 'current-password';
            $('authMsg').innerText = '';
        }

        async function submitAuth(e) {
            e.preventDefault();
            const email = $('authEmail').value.trim(), password = $('authPass').value;
            const signup = authMode === 'signup';
            const { data, error } = signup
                ? await sb.auth.signUp({ email, password, options: { data: { name: $('authName').value.trim() } } })
                : await sb.auth.signInWithPassword({ email, password });
            if (error) {
                $('authMsg').innerText = /invalid login/i.test(error.message) ? 'E-mail ou senha incorretos.' : error.message;
                return;
            }
            if (signup && !data.session) { $('authMsg').innerText = 'Conta criada. Confirme seu e-mail para entrar.'; return; }
            e.target.reset();
            closeModal('authModal');
            showToast('Tudo certo, você está dentro!');
        }

        function authBtnClick() { me ? sb.auth.signOut() : openAuth('login'); }

        async function refreshSession() {
            profile = null;
            if (me) {
                const { data } = await sb.from('profiles').select('name, vendor_code').eq('id', me.id).maybeSingle();
                profile = data;
                if (profile) { const a = await sb.rpc('is_admin'); profile.is_admin = a.data === true; }
            }
            const isAdmin = !!(profile && profile.is_admin);
            $('authBtn').innerText = me ? 'Sair' : 'Entrar';
            $('adminBadge').style.display = isAdmin ? 'inline-block' : 'none';
            $('btnDashAdmin').style.display = isAdmin ? 'block' : 'none';
            loadDashboard();
            loadProfileSection();
        }

        async function loadProfileSection() {
            const logged = !!(me && sb);
            $('profileGate').style.display = logged ? 'none' : 'block';
            $('profileContent').style.display = logged ? 'block' : 'none';
            if (!logged) return;

            if (profile) {
                $('profName').value = profile.name || '';
                $('profCode').value = profile.vendor_code || '';
                $('custName').value = profile.name || '';
            }

            const [secRes, addrRes, buyRes] = await Promise.all([
                sb.from('profile_secrets').select('pix_key').eq('user_id', me.id).maybeSingle(),
                sb.from('user_addresses').select('*').eq('user_id', me.id).order('created_at', { ascending: false }),
                sb.from('orders').select('id, product_title, price, status, payment_status, created_at').eq('buyer_id', me.id).order('created_at', { ascending: false })
            ]);

            $('profPix').value = (secRes.data && secRes.data.pix_key) || '';
            myAddresses = addrRes.data || [];

            $('addressesList').innerHTML = myAddresses.length
                ? myAddresses.map(a => `
                    <div class="addr-row" style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                        <div>
                            <strong style="font-size:0.85rem;">${esc(a.label)}</strong>
                            <p style="font-size:0.76rem;">${esc(a.street)}, ${esc(a.number)} - ${esc(a.neighborhood)} (${esc(a.city_state)})</p>
                        </div>
                        <button class="btn btn-danger btn-sm" style="width:auto;" onclick="deleteAddress('${esc(a.id)}')">Excluir</button>
                    </div>`).join('')
                : '<p style="margin-top:8px;">Nenhum endereço cadastrado.</p>';

            const purchases = buyRes.data || [];
            const codes = {};
            ((await sb.rpc('my_delivery_codes')).data || []).forEach(c => codes[c.order_id] = c.delivery_code);
            $('myPurchasesList').innerHTML = purchases.length
                ? purchases.map(o => `
                    <div class="order-row">
                        <div style="display:flex; justify-content:space-between;">
                            <strong style="font-size:0.86rem;">${esc(o.product_title)}</strong>
                            <span class="pill ${o.status === 'entregue' ? 'pill-ok' : 'pill-warn'}">${esc(o.status)}</span>
                        </div>
                        <p style="font-size:0.78rem; margin-top:4px;">Valor: ${brl(o.price)} · Pgto: ${esc(o.payment_status)}</p>
                        <p style="font-size:0.82rem; color:var(--accent); font-weight:700; margin-top:4px;">Código de Entrega: ${esc(codes[o.id] || '—')}</p>
                    </div>`).join('')
                : '<p style="margin-top:8px;">Nenhuma compra realizada.</p>';
        }

        async function saveProfile(e) {
            e.preventDefault();
            const name = $('profName').value.trim();
            const pix = $('profPix').value.trim();

            const { error: pErr } = await sb.from('profiles').update({ name }).eq('id', me.id);
            const { error: sErr } = await sb.from('profile_secrets').upsert({ user_id: me.id, pix_key: pix });

            if (pErr || sErr) { showToast('Erro ao salvar perfil'); return; }
            profile.name = name;
            showToast('Perfil e chave PIX atualizados!');
        }

        function openAddressModal() { $('addressModal').classList.add('active'); }

        async function saveAddress(e) {
            e.preventDefault();
            const { error } = await sb.from('user_addresses').insert({
                label: $('addrLabel').value.trim(),
                cep: $('addrCep').value.trim(),
                street: $('addrStreet').value.trim(),
                number: $('addrNum').value.trim(),
                neighborhood: $('addrNeigh').value.trim(),
                city_state: $('addrCity').value.trim()
            });
            if (error) { showToast('Erro ao salvar endereço'); return; }
            e.target.reset();
            closeModal('addressModal');
            showToast('Endereço salvo!');
            loadProfileSection();
        }

        async function deleteAddress(id) {
            await sb.from('user_addresses').delete().eq('id', id);
            showToast('Endereço removido');
            loadProfileSection();
        }

        // ===== PAINÉIS (CRIADOR, VENDEDOR, ADMIN) =====
        async function loadDashboard() {
            const logged = !!(me && sb);
            $('panelGate').style.display = logged ? 'none' : 'block';
            document.querySelector('.dash-toggle').style.display = logged ? 'flex' : 'none';
            if (!logged) {
                $('panelCriador').style.display = 'none';
                $('panelVendedor').style.display = 'none';
                $('panelAdmin').style.display = 'none';
                return;
            }

            const currentView = $('btnDashAdmin').classList.contains('active') ? 'admin'
                : ($('btnDashVendedor').classList.contains('active') ? 'vendedor' : 'criador');
            switchDashView(currentView);
            if (profile) $('myLink').innerText = myLink();

            const [cr, ve, ck] = await Promise.all([
                sb.from('orders').select(ORD_COLS).eq('creator_id', me.id).order('created_at', { ascending: false }),
                sb.from('vendor_sales').select('commission').eq('payment_status', 'pago'),
                sb.from('clicks').select('id', { count: 'exact', head: true }).eq('vendor_id', me.id)
            ]);

            const mine = cr.data || [], sold = ve.data || [], clicks = ck.count || 0;
            const gross = sum(mine, 'price');
            const net = sum(mine, 'creator_net');
            const taxes = sum(mine, 'platform_fee') + sum(mine, 'commission');

            $('sCrFat').innerText = brl(gross);
            $('sCrLiq').innerText = brl(net);
            $('sCrTax').innerText = brl(taxes);
            $('sCrEnv').innerText = mine.filter(o => o.status === 'pendente').length + ' pedidos';

            $('creatorOrdersList').innerHTML = mine.length
                ? mine.map(o => `
                    <div class="order-row">
                        <div style="display:flex; justify-content:space-between; align-items:center;">
                            <strong style="font-size:0.86rem;">${esc(o.product_title)}</strong>
                            <span class="pill ${o.status === 'entregue' ? 'pill-ok' : 'pill-warn'}">${esc(o.status)}</span>
                        </div>
                        <p style="font-size:0.76rem; margin-top:4px;">Cliente: ${esc(o.customer_name)} · Líquido: ${brl(o.creator_net)}</p>
                        <p style="font-size:0.74rem; margin-top:2px;">Entrega: ${esc(o.address)}</p>
                        ${o.status !== 'entregue' && o.status !== 'cancelado' ? `
                            <div style="display:flex; gap:6px; margin-top:8px;">
                                <input type="text" id="code_${esc(o.id)}" maxlength="6" placeholder="Cód. 6 dígitos" style="flex:1; height:36px; background:var(--bg-input); border:1px solid var(--border); border-radius:8px; color:#fff; padding:0 8px; font-size:0.8rem;">
                                <button class="btn btn-accent btn-sm" style="width:auto;" onclick="confirmOrderDelivery('${esc(o.id)}')">Confirmar</button>
                            </div>` : ''}
                    </div>`).join('')
                : '<p style="margin-top:8px;">Nenhuma venda ainda.</p>';

            $('sVeCli').innerText = clicks;
            $('sVeVen').innerText = sold.length;
            $('sVeConv').innerText = clicks ? (sold.length / clicks * 100).toFixed(1) + '%' : '—';
            $('sVeCom').innerText = brl(sum(sold, 'commission'));

            if (profile && profile.is_admin) loadAdminPanel();
        }

        async function confirmOrderDelivery(orderId) {
            const code = ($('code_' + orderId)?.value || '').trim();
            if (code.length !== 6) { showToast('Digite o código de 6 dígitos'); return; }
            const { data, error } = await sb.rpc('confirm_delivery', { p_order_id: orderId, p_code: code });
            if (error) { showToast(error.message); return; }
            if (!data) { showToast('Código incorreto'); return; }
            showToast('Entrega confirmada!');
            loadDashboard();
        }

        async function loadAdminPanel() {
            const [allOrd, allProd] = await Promise.all([
                sb.from('orders').select(ORD_COLS).order('created_at', { ascending: false }).limit(30),
                sb.from('products').select('id, title, price, active, profiles(name)').order('created_at', { ascending: false })
            ]);

            const ords = allOrd.data || [];
            const prods = allProd.data || [];

            $('sAdGmv').innerText = brl(sum(ords, 'price'));
            $('sAdFee').innerText = brl(sum(ords, 'platform_fee'));
            $('sAdOrd').innerText = ords.length;
            $('sAdPct').innerText = platformFeePct + '%';
            loadAdminWithdrawals();
            $('adminFeeInput').value = platformFeePct;

            $('adminProductsList').innerHTML = prods.map(p => `
                <div class="order-row" style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                    <div>
                        <strong style="font-size:0.84rem;">${esc(p.title)}</strong>
                        <p style="font-size:0.74rem;">${esc(p.profiles && p.profiles.name)} · ${brl(p.price)}</p>
                    </div>
                    <button class="btn ${p.active ? 'btn-danger' : 'btn-accent'} btn-sm" style="width:auto;" onclick="toggleProductActive('${esc(p.id)}', ${!p.active})">
                        ${p.active ? 'Pausar' : 'Ativar'}
                    </button>
                </div>`).join('');

            $('adminOrdersList').innerHTML = ords.map(o => `
                <div class="order-row">
                    <div style="display:flex; justify-content:space-between;">
                        <strong style="font-size:0.82rem;">${esc(o.product_title)}</strong>
                        <span class="pill pill-info">${esc(o.status)}</span>
                    </div>
                    <p style="font-size:0.74rem; margin-top:4px;">Total: ${brl(o.price)} · Taxa NEXA: <strong style="color:var(--accent);">${brl(o.platform_fee)}</strong></p>
                </div>`).join('');
        }

        async function savePlatformFee() {
            const val = parseFloat($('adminFeeInput').value);
            if (isNaN(val) || val < 0 || val > 50) { showToast('Taxa inválida (0% a 50%)'); return; }
            const { error } = await sb.from('platform_settings').update({ fee_percent: val }).eq('id', 1);
            if (error) { showToast('Erro ao atualizar taxa'); return; }
            platformFeePct = val;
            $('feeHint').innerText = val + '%';
            showToast('Taxa da NEXA atualizada para ' + val + '%');
            loadAdminPanel();
        }

        async function toggleProductActive(id, newState) {
            await sb.from('products').update({ active: newState }).eq('id', id);
            showToast(newState ? 'Produto ativado' : 'Produto pausado');
            loadAdminPanel();
            loadProducts();
        }

        function switchDashView(type) {
            $('btnDashCriador').classList.toggle('active', type === 'criador');
            $('btnDashVendedor').classList.toggle('active', type === 'vendedor');
            $('btnDashAdmin').classList.toggle('active', type === 'admin');
            $('panelCriador').style.display = type === 'criador' ? 'block' : 'none';
            $('panelVendedor').style.display = type === 'vendedor' ? 'block' : 'none';
            $('panelAdmin').style.display = type === 'admin' ? 'block' : 'none';
        }

        // ===== NAVEGAÇÃO & CHECKOUT =====
        function switchTab(tabId) {
            document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active'));
            $('tab-' + tabId)?.classList.add('active');
            document.querySelector(`.nav-item[data-tab="${tabId}"]`)?.classList.add('active');
            if (tabId === 'catalogo') loadProducts();
            if (tabId === 'paineis') loadDashboard();
            if (tabId === 'perfil') { loadProfileSection(); loadWithdraw(); }
        }

        const myLink = () => `${location.origin}${location.pathname}?v=${profile.vendor_code}`;

        async function copyVendorLink() {
            if (!me || !profile) { openAuth('signup'); showToast('Crie uma conta para ter seu link'); return; }
            try { await navigator.clipboard.writeText(myLink()); showToast('Link de vendedor copiado!'); }
            catch (e) { showToast('Link: ' + myLink()); }
        }

        function openCheckout(productId) {
            if (!me) { openAuth('login'); showToast('Entre para comprar'); return; }
            selectedProduct = products.find(p => p.id === productId);
            if (!selectedProduct) return;
            $('modalProductTitle').innerText = selectedProduct.title;
            $('modalProductPrice').value = brl(selectedProduct.price);
            const ref = getRef();
            $('modalVendorInfo').innerText = ref ? `✓ Indicação de: ${ref}` : 'Venda direta sem intermediário';

            if (myAddresses.length) {
                $('savedAddrPickerGroup').style.display = 'block';
                $('savedAddrSelect').innerHTML = `<option value="">Preencher manualmente...</option>` +
                    myAddresses.map((a, idx) => `<option value="${idx}">${esc(a.label)} — ${esc(a.street)}, ${esc(a.number)}</option>`).join('');
            } else {
                $('savedAddrPickerGroup').style.display = 'none';
            }
            $('checkoutModal').classList.add('active');
        }

        function fillCheckoutAddress() {
            const idx = $('savedAddrSelect').value;
            if (idx === '') return;
            const a = myAddresses[Number(idx)];
            if (!a) return;
            $('chkCep').value = a.cep;
            $('chkStreet').value = a.street;
            $('chkNum').value = a.number;
            $('chkNeigh').value = a.neighborhood;
            $('chkCity').value = a.city_state;
        }

        function closeModal(id = 'checkoutModal') { $(id).classList.remove('active'); }

        async function processOrder(e) {
            e.preventDefault();
            if (!sb || !selectedProduct) return;
            const btn = e.target.querySelector('button[type=submit]');
            btn.disabled = true;

            const fullAddress = `${$('chkStreet').value.trim()}, ${$('chkNum').value.trim()} - ${$('chkNeigh').value.trim()}, ${$('chkCity').value.trim()} (CEP: ${$('chkCep').value.trim()})`;
            const ref = getRef();

            const { data, error } = await sb.rpc('create_order', {
                p_product: selectedProduct.id,
                p_vendor_code: ref,
                p_name: $('custName').value.trim(),
                p_address: fullAddress
            });

            btn.disabled = false;
            if (error) { showToast('Erro: ' + error.message); return; }

            e.target.reset();
            closeModal();
            const dCode = data && data.delivery_code ? ` | Cód. Entrega: ${data.delivery_code}` : '';
            showToast(`Pedido confirmado!${dCode}`);
            loadDashboard();
            loadProfileSection();
        }

        function showToast(text) {
            const t = $('toast');
            t.innerText = text;
            t.style.display = 'block';
            setTimeout(() => { t.style.display = 'none'; }, 4000);
        }

        // ===== SAQUE =====
        const cardCss = 'margin-bottom:12px;';
        const inpCss = 'flex:1; height:40px; background:var(--bg-input); border:1px solid var(--border); border-radius:8px; color:#fff; padding:0 10px; font-size:0.9rem;';
        const wdPill = st => st === 'pago' ? 'pill-ok' : st === 'recusado' ? 'pill-info' : 'pill-warn';

        async function loadWithdraw() {
            if (!me || !sb) return;
            if (!$('wdCard')) {
                $('myPurchasesList').parentElement.insertAdjacentHTML('beforebegin', `
                <div class="card" id="wdCard" style="${cardCss}">
                    <h3>Meu saldo e saque</h3>
                    <p style="margin-top:6px; font-size:0.8rem;">Disponível para saque</p>
                    <h2 id="wdAvail" style="margin:2px 0 0;">R$ 0,00</h2>
                    <p id="wdPend" style="font-size:0.76rem;"></p>
                    <div style="display:flex; gap:6px; margin-top:10px;">
                        <input id="wdAmount" type="text" inputmode="decimal" placeholder="Valor (máx. R$ 100.000)" style="${inpCss}">
                        <button class="btn btn-accent btn-sm" style="width:auto;" onclick="requestWithdraw()">Sacar</button>
                    </div>
                    <p style="font-size:0.72rem; margin-top:6px;">Cai na chave PIX do seu perfil. O saldo libera quando o pedido é pago e entregue.</p>
                    <div id="wdList" style="margin-top:8px;"></div>
                </div>`);
            }
            const [b, w] = await Promise.all([
                sb.rpc('my_balance'),
                sb.from('withdrawals').select('id, amount, status, created_at').eq('user_id', me.id).order('created_at', { ascending: false }).limit(10)
            ]);
            const bal = b.data || {};
            $('wdAvail').innerText = brl(bal.available);
            $('wdPend').innerText = Number(bal.pending) > 0 ? 'A liberar após entrega: ' + brl(bal.pending) : '';
            $('wdList').innerHTML = (w.data || []).map(x => `
                <div class="order-row" style="display:flex; justify-content:space-between;">
                    <span style="font-size:0.82rem;">${brl(x.amount)} · ${new Date(x.created_at).toLocaleDateString('pt-BR')}</span>
                    <span class="pill ${wdPill(x.status)}">${esc(x.status)}</span>
                </div>`).join('');
        }

        async function requestWithdraw() {
            let v = ($('wdAmount').value || '').trim();
            v = v.includes(',') ? v.replace(/\./g, '').replace(',', '.') : v;
            const amount = parseFloat(v);
            if (!(amount > 0)) { showToast('Informe um valor válido'); return; }
            if (amount > 100000) { showToast('Máximo por saque: R$ 100.000,00'); return; }
            const { error } = await sb.rpc('request_withdrawal', { p_amount: amount });
            if (error) { showToast(error.message); return; }
            $('wdAmount').value = '';
            showToast('Saque solicitado!');
            loadWithdraw();
        }

        async function loadAdminWithdrawals() {
            if (!$('adWdCard')) {
                $('adminOrdersList').parentElement.insertAdjacentHTML('beforebegin',
                    `<div class="card" id="adWdCard" style="${cardCss}"><h3>Saques pendentes</h3><div id="adWdList" style="margin-top:8px;"></div></div>`);
            }
            const { data } = await sb.from('withdrawals').select('id, amount, pix_key, created_at, profiles(name)').eq('status', 'pendente').order('created_at');
            $('adWdList').innerHTML = (data || []).length ? data.map(x => `
                <div class="order-row">
                    <strong style="font-size:0.84rem;">${brl(x.amount)} · ${esc(x.profiles && x.profiles.name)}</strong>
                    <p style="font-size:0.74rem; margin-top:2px;">PIX: ${esc(x.pix_key)}</p>
                    <div style="display:flex; gap:6px; margin-top:6px;">
                        <button class="btn btn-accent btn-sm" onclick="adminWithdraw('${esc(x.id)}','pago')">PIX feito</button>
                        <button class="btn btn-danger btn-sm" onclick="adminWithdraw('${esc(x.id)}','recusado')">Recusar</button>
                    </div>
                </div>`).join('') : '<p>Nenhum saque pendente.</p>';
        }

        async function adminWithdraw(id, status) {
            const { error } = await sb.rpc('admin_set_withdrawal', { p_id: id, p_status: status });
            if (error) { showToast(error.message); return; }
            showToast(status === 'pago' ? 'Saque marcado como pago' : 'Saque recusado');
            loadAdminWithdrawals();
        }

        document.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            $('productGrid').addEventListener('click', e => {
                const b = e.target.closest('[data-act]');
                if (!b) return;
                b.dataset.act === 'sell' ? copyVendorLink() : openCheckout(b.dataset.id);
            });
            initRef();
            loadPlatformFee();
            loadProducts();
            if (sb) {
                sb.auth.onAuthStateChange((_evt, session) => {
                    me = session ? session.user : null;
                    setTimeout(refreshSession, 0);
                });
            }
        });
    </script>
</body>
</html>
