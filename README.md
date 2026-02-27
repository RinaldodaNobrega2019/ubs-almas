<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UBS Almas - Sistema de Transporte (Com Persistência)</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #0066cc;
            --secondary: #00a86b;
            --danger: #dc3545;
            --warning: #ffc107;
            --light: #f8f9fa;
            --dark: #343a40;
            --shadow: 0 2px 10px rgba(0,0,0,0.1);
            --radius: 8px;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: var(--dark);
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            background: white;
            border-radius: var(--radius);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .logo-area {
            display: flex;
            gap: 20px;
            align-items: center;
        }

        .logo-placeholder {
            width: 80px;
            height: 80px;
            background: var(--light);
            border: 2px dashed var(--primary);
            border-radius: var(--radius);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 12px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            overflow: hidden;
        }

        .logo-placeholder:hover {
            background: #e3f2fd;
            transform: scale(1.05);
        }

        .logo-placeholder img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }

        .header-info h1 {
            color: var(--primary);
            font-size: 24px;
            margin-bottom: 5px;
        }

        .header-info p {
            color: #666;
            font-size: 14px;
        }

        .backup-bar {
            background: #fff3cd;
            border: 1px solid #ffc107;
            border-radius: var(--radius);
            padding: 10px 15px;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }

        nav {
            background: white;
            border-radius: var(--radius);
            padding: 15px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        nav button {
            padding: 10px 20px;
            border: none;
            background: var(--light);
            color: var(--dark);
            border-radius: var(--radius);
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        nav button:hover, nav button.active {
            background: var(--primary);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,102,204,0.3);
        }

        .content-section {
            background: white;
            border-radius: var(--radius);
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: var(--shadow);
            display: none;
            animation: fadeIn 0.3s ease-in;
        }

        .content-section.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid #eee;
            flex-wrap: wrap;
            gap: 10px;
        }

        .section-header h2 {
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            text-decoration: none;
            font-size: 14px;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-success {
            background: var(--secondary);
            color: white;
        }

        .btn-danger {
            background: var(--danger);
            color: white;
        }

        .btn-warning {
            background: var(--warning);
            color: var(--dark);
        }

        .btn-info {
            background: #17a2b8;
            color: white;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            font-weight: 600;
            margin-bottom: 5px;
            color: #555;
            font-size: 14px;
        }

        .form-group input, .form-group select, .form-group textarea {
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: var(--radius);
            font-size: 14px;
            transition: border-color 0.3s;
        }

        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        }

        .form-group small {
            color: #888;
            font-size: 12px;
            margin-top: 3px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background: white;
            border-radius: var(--radius);
            overflow: hidden;
        }

        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }

        th {
            background: var(--primary);
            color: white;
            font-weight: 600;
            text-transform: uppercase;
            font-size: 12px;
            letter-spacing: 0.5px;
        }

        tr:hover {
            background: #f8f9fa;
        }

        .badge {
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 600;
        }

        .badge-success {
            background: #d4edda;
            color: #155724;
        }

        .badge-warning {
            background: #fff3cd;
            color: #856404;
        }

        .badge-info {
            background: #d1ecf1;
            color: #0c5460;
        }

        .badge-danger {
            background: #f8d7da;
            color: #721c24;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(5px);
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: var(--radius);
            max-width: 800px;
            width: 90%;
            max-height: 90vh;
            overflow-y: auto;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid #eee;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 28px;
            cursor: pointer;
            color: #999;
            line-height: 1;
        }

        .close-btn:hover {
            color: var(--danger);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: linear-gradient(135deg, var(--primary), #0052a3);
            color: white;
            padding: 20px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
        }

        .stat-card h3 {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: 10px;
        }

        .stat-card .number {
            font-size: 32px;
            font-weight: bold;
        }

        .acomp-card {
            background: #f8f9fa;
            border-left: 4px solid var(--secondary);
            padding: 15px;
            margin-top: 10px;
            border-radius: 0 var(--radius) var(--radius) 0;
        }

        .print-area {
            background: white;
            padding: 40px;
            border: 1px solid #ddd;
            margin-top: 20px;
        }

        .print-header {
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 2px solid #333;
            padding-bottom: 20px;
        }

        .print-table {
            width: 100%;
            border-collapse: collapse;
        }

        .print-table th, .print-table td {
            border: 1px solid #333;
            padding: 8px;
        }

        @media print {
            body * {
                visibility: hidden;
            }
            .print-area, .print-area * {
                visibility: visible;
            }
            .print-area {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
            }
            .no-print {
                display: none !important;
            }
        }

        .vehicle-capacity {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 5px 10px;
            background: #e3f2fd;
            border-radius: 20px;
            font-size: 12px;
            color: var(--primary);
        }

        .alert {
            padding: 15px;
            border-radius: var(--radius);
            margin-bottom: 20px;
            display: none;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-danger {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .alert-warning {
            background: #fff3cd;
            color: #856404;
            border: 1px solid #ffc107;
        }

        .filter-bar {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .filter-bar input, .filter-bar select {
            padding: 8px 12px;
            border: 2px solid #ddd;
            border-radius: var(--radius);
        }

        .action-btns {
            display: flex;
            gap: 5px;
        }

        .btn-icon {
            padding: 6px 10px;
            font-size: 14px;
        }

        .acompanhante-section {
            background: #f8f9fa;
            padding: 20px;
            border-radius: var(--radius);
            margin-top: 15px;
            border: 2px dashed #ddd;
        }

        .checkbox-wrapper {
            display: flex;
            align-items: center;
            gap: 10px;
            margin: 10px 0;
        }

        .checkbox-wrapper input[type="checkbox"] {
            width: 20px;
            height: 20px;
            cursor: pointer;
        }

        .lotacao-bar {
            height: 30px;
            background: #e9ecef;
            border-radius: 15px;
            overflow: hidden;
            margin-top: 10px;
            position: relative;
        }

        .lotacao-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--secondary), #00d084);
            transition: width 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 12px;
        }

        .lotacao-fill.warning {
            background: linear-gradient(90deg, var(--warning), #ff9800);
        }

        .lotacao-fill.danger {
            background: linear-gradient(90deg, var(--danger), #ff5722);
        }

        .trip-type {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 12px;
        }

        .trip-ida {
            background: #e3f2fd;
            color: #1976d2;
        }

        .trip-volta {
            background: #fce4ec;
            color: #c2185b;
        }

        .trip-ida-volta {
            background: #f3e5f5;
            color: #7b1fa2;
        }

        .data-info {
            background: #e3f2fd;
            border-left: 4px solid var(--primary);
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 0 var(--radius) var(--radius) 0;
        }

        .empty-state {
            text-align: center;
            padding: 40px;
            color: #666;
        }

        .empty-state-icon {
            font-size: 48px;
            margin-bottom: 10px;
        }

        @media (max-width: 768px) {
            .form-grid {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                flex-direction: column;
            }
            
            header {
                flex-direction: column;
                text-align: center;
            }
            
            .backup-bar {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header com Logos -->
        <header>
            <div class="logo-area">
                <div class="logo-placeholder" onclick="document.getElementById('logoPrefeitura').click()" title="Clique para adicionar logo da Prefeitura">
                    <span id="textLogoPref">Logo<br>Prefeitura</span>
                    <input type="file" id="logoPrefeitura" accept="image/*" style="display: none;" onchange="loadLogo(this, 'pref')">
                </div>
                <div class="logo-placeholder" onclick="document.getElementById('logoSaude').click()" title="Clique para adicionar logo da Secretaria de Saúde">
                    <span id="textLogoSaude">Logo<br>Secretaria<br>de Saúde</span>
                    <input type="file" id="logoSaude" accept="image/*" style="display: none;" onchange="loadLogo(this, 'saude')">
                </div>
                <div class="header-info">
                    <h1>🏥 UBS Almas - TO</h1>
                    <p>Sistema de Gerenciamento de Transporte de Pacientes</p>
                    <small>Secretaria Municipal de Saúde de Almas</small>
                </div>
            </div>
            <div style="text-align: right;">
                <div id="clock" style="font-size: 24px; font-weight: bold; color: var(--primary);"></div>
                <div id="date" style="color: #666; font-size: 14px;"></div>
            </div>
        </header>

        <!-- Barra de Backup -->
        <div class="backup-bar">
            <div>
                <strong>💾 Dados salvos automaticamente!</strong>
                <span style="margin-left: 10px; font-size: 14px;">Último backup: <span id="lastBackup">Nunca</span></span>
            </div>
            <div style="display: flex; gap: 10px;">
                <button class="btn btn-success" onclick="exportarDados()">📥 Exportar Dados (Backup)</button>
                <button class="btn btn-warning" onclick="document.getElementById('importFile').click()">📤 Importar Dados</button>
                <input type="file" id="importFile" style="display: none;" accept=".json" onchange="importarDados(this)">
            </div>
        </div>

        <!-- Navegação -->
        <nav>
            <ul>
                <li><button class="nav-btn active" onclick="showSection('dashboard')">📊 Dashboard</button></li>
                <li><button class="nav-btn" onclick="showSection('pacientes')">👥 Pacientes</button></li>
                <li><button class="nav-btn" onclick="showSection('motoristas')">🚗 Motoristas</button></li>
                <li><button class="nav-btn" onclick="showSection('veiculos')">🚌 Veículos</button></li>
                <li><button class="nav-btn" onclick="showSection('viagens')">🗺️ Alocar Viagem</button></li>
                <li><button class="nav-btn" onclick="showSection('relatorios')">📈 Relatórios</button></li>
            </ul>
        </nav>

        <!-- Alertas -->
        <div id="alertSuccess" class="alert alert-success"></div>
        <div id="alertDanger" class="alert alert-danger"></div>
        <div id="alertWarning" class="alert alert-warning"></div>

        <!-- Dashboard -->
        <section id="dashboard" class="content-section active">
            <div class="section-header">
                <h2>📊 Painel de Controle</h2>
            </div>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <h3>Total de Pacientes</h3>
                    <div class="number" id="statPacientes">0</div>
                </div>
                <div class="stat-card" style="background: linear-gradient(135deg, var(--secondary), #008f5a);">
                    <h3>Motoristas Ativos</h3>
                    <div class="number" id="statMotoristas">0</div>
                </div>
                <div class="stat-card" style="background: linear-gradient(135deg, #6f42c1, #5a32a3);">
                    <h3>Veículos Disponíveis</h3>
                    <div class="number" id="statVeiculos">0</div>
                </div>
                <div class="stat-card" style="background: linear-gradient(135deg, var(--warning), #e6a700);">
                    <h3>Viagens Hoje</h3>
                    <div class="number" id="statViagens">0</div>
                </div>
            </div>

            <div class="data-info">
                <strong>📋 Instruções rápidas:</strong>
                <ul style="margin-left: 20px; margin-top: 5px;">
                    <li>Cadastre motoristas, veículos e pacientes nas abas correspondentes</li>
                    <li>Use "Alocar Viagem" para organizar o transporte do dia</li>
                    <li>Imprima a lista para entregar ao motorista</li>
                    <li>Exporte os dados regularmente para fazer backup</li>
                </ul>
            </div>

            <h3 style="margin: 30px 0 15px; color: var(--primary);">📅 Próximas Viagens Agendadas</h3>
            <div id="proximasViagensContainer">
                <table id="tableProximasViagens">
                    <thead>
                        <tr>
                            <th>Data</th>
                            <th>Veículo</th>
                            <th>Motorista</th>
                            <th>Destino</th>
                            <th>Pacientes</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </section>

        <!-- Pacientes -->
        <section id="pacientes" class="content-section">
            <div class="section-header">
                <h2>👥 Cadastro de Pacientes</h2>
                <button class="btn btn-primary" onclick="openModal('modalPaciente')">+ Novo Paciente</button>
            </div>

            <div class="filter-bar">
                <input type="text" id="searchPaciente" placeholder="Buscar paciente..." onkeyup="filterPacientes()">
                <select id="filterTipo" onchange="filterPacientes()">
                    <option value="">Todos os tipos</option>
                    <option value="ida">Somente Ida</option>
                    <option value="volta">Somente Volta</option>
                    <option value="ida-volta">Ida e Volta</option>
                </select>
                <button class="btn btn-info" onclick="limparFiltrosPacientes()">Limpar Filtros</button>
            </div>

            <div id="pacientesContainer">
                <table id="tablePacientes">
                    <thead>
                        <tr>
                            <th>Nome</th>
                            <th>Documento</th>
                            <th>Telefone</th>
                            <th>Local de Atendimento</th>
                            <th>Data</th>
                            <th>Tipo</th>
                            <th>Acompanhante</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </section>

        <!-- Motoristas -->
        <section id="motoristas" class="content-section">
            <div class="section-header">
                <h2>🚗 Cadastro de Motoristas</h2>
                <button class="btn btn-primary" onclick="openModal('modalMotorista')">+ Novo Motorista</button>
            </div>

            <div id="motoristasContainer">
                <table id="tableMotoristas">
                    <thead>
                        <tr>
                            <th>Nome Completo</th>
                            <th>Telefone</th>
                            <th>Documento</th>
                            <th>Tipo Doc</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </section>

        <!-- Veículos -->
        <section id="veiculos" class="content-section">
            <div class="section-header">
                <h2>🚌 Cadastro de Veículos</h2>
                <button class="btn btn-primary" onclick="openModal('modalVeiculo')">+ Novo Veículo</button>
            </div>

            <div id="veiculosContainer">
                <table id="tableVeiculos">
                    <thead>
                        <tr>
                            <th>Tipo</th>
                            <th>Placa</th>
                            <th>Capacidade</th>
                            <th>Lotação Atual</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </section>

        <!-- Viagens -->
        <section id="viagens" class="content-section">
            <div class="section-header">
                <h2>🗺️ Alocação de Viagens</h2>
                <button class="btn btn-success" onclick="openModal('modalAlocacao')">+ Nova Alocação</button>
            </div>

            <div id="listaViagens"></div>
        </section>

        <!-- Relatórios -->
        <section id="relatorios" class="content-section">
            <div class="section-header">
                <h2>📈 Relatórios e Estatísticas</h2>
            </div>

            <div class="form-grid" style="margin-bottom: 30px;">
                <div class="form-group">
                    <label>Data Inicial</label>
                    <input type="date" id="relDataInicio">
                </div>
                <div class="form-group">
                    <label>Data Final</label>
                    <input type="date" id="relDataFim">
                </div>
                <div class="form-group">
                    <label>Tipo de Relatório</label>
                    <select id="tipoRelatorio">
                        <option value="pacientes">Pacientes Atendidos</option>
                        <option value="atendimentos">Atendimentos em Palmas</option>
                        <option value="pericias">Perícias Realizadas</option>
                        <option value="motoristas">Desempenho Motoristas</option>
                        <option value="veiculos">Utilização de Veículos</option>
                    </select>
                </div>
                <div class="form-group" style="display: flex; align-items: end;">
                    <button class="btn btn-primary" onclick="gerarRelatorio()">📊 Gerar Relatório</button>
                </div>
            </div>

            <div id="resultadoRelatorio"></div>
        </section>
    </div>

    <!-- Modal Paciente -->
    <div id="modalPaciente" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="tituloModalPaciente">Cadastrar Paciente</h2>
                <button class="close-btn" onclick="closeModal('modalPaciente')">&times;</button>
            </div>
            <form id="formPaciente" onsubmit="savePaciente(event)">
                <input type="hidden" id="pacienteId">
                <div class="form-grid">
                    <div class="form-group">
                        <label>Nome Completo *</label>
                        <input type="text" id="pacNome" required>
                    </div>
                    <div class="form-group">
                        <label>Tipo de Documento *</label>
                        <select id="pacTipoDoc" required>
                            <option value="SUS">Cartão SUS</option>
                            <option value="RG">RG</option>
                            <option value="CPF">CPF</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Número do Documento *</label>
                        <input type="text" id="pacDocumento" required>
                    </div>
                    <div class="form-group">
                        <label>Telefone *</label>
                        <input type="tel" id="pacTelefone" required placeholder="(00) 00000-0000">
                    </div>
                    <div class="form-group">
                        <label>Data de Nascimento *</label>
                        <input type="date" id="pacNascimento" required>
                    </div>
                    <div class="form-group">
                        <label>Local de Atendimento *</label>
                        <input type="text" id="pacLocal" required placeholder="Ex: Hospital de Palmas, CAPS, etc">
                    </div>
                    <div class="form-group">
                        <label>Horário de Atendimento *</label>
                        <input type="time" id="pacHorario" required>
                    </div>
                    <div class="form-group">
                        <label>Procedimento *</label>
                        <input type="text" id="pacProcedimento" required placeholder="Ex: Consulta, Exame, Cirurgia">
                    </div>
                    <div class="form-group">
                        <label>Tipo de Deslocamento *</label>
                        <select id="pacTipoViagem" required>
                            <option value="ida">Só vai (Ida)</option>
                            <option value="volta">Só volta (Retorno)</option>
                            <option value="ida-volta">Vai e Volta</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Data do Atendimento *</label>
                        <input type="date" id="pacDataAtendimento" required>
                    </div>
                </div>

                <div class="checkbox-wrapper">
                    <input type="checkbox" id="pacBuscarCasa" onchange="toggleEndereco()">
                    <label for="pacBuscarCasa" style="margin: 0; cursor: pointer;">Necessita buscar em casa (domicílio)</label>
                </div>

                <div id="enderecoCasa" style="display: none;" class="form-grid">
                    <div class="form-group" style="grid-column: 1 / -1;">
                        <label>Endereço Completo</label>
                        <input type="text" id="pacEndereco" placeholder="Rua, número, bairro">
                    </div>
                </div>

                <div class="checkbox-wrapper">
                    <input type="checkbox" id="pacTemAcompanhante" onchange="toggleAcompanhante()">
                    <label for="pacTemAcompanhante" style="margin: 0; cursor: pointer;">Possui acompanhante</label>
                </div>

                <div id="dadosAcompanhante" style="display: none;" class="acompanhante-section">
                    <h4>Dados do Acompanhante</h4>
                    <div class="form-grid">
                        <div class="form-group">
                            <label>Nome Completo *</label>
                            <input type="text" id="acompNome">
                        </div>
                        <div class="form-group">
                            <label>Tipo de Documento *</label>
                            <select id="acompTipoDoc">
                                <option value="SUS">Cartão SUS</option>
                                <option value="RG">RG</option>
                                <option value="CPF">CPF</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Número do Documento *</label>
                            <input type="text" id="acompDocumento">
                        </div>
                        <div class="form-group">
                            <label>Telefone *</label>
                            <input type="tel" id="acompTelefone" placeholder="(00) 00000-0000">
                        </div>
                        <div class="form-group">
                            <label>Data de Nascimento *</label>
                            <input type="date" id="acompNascimento">
                        </div>
                    </div>
                </div>

                <div style="margin-top: 20px; text-align: right;">
                    <button type="button" class="btn" onclick="closeModal('modalPaciente')" style="margin-right: 10px;">Cancelar</button>
                    <button type="submit" class="btn btn-primary">💾 Salvar Paciente</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Motorista -->
    <div id="modalMotorista" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="tituloModalMotorista">Cadastrar Motorista</h2>
                <button class="close-btn" onclick="closeModal('modalMotorista')">&times;</button>
            </div>
            <form id="formMotorista" onsubmit="saveMotorista(event)">
                <input type="hidden" id="motoristaId">
                <div class="form-grid">
                    <div class="form-group">
                        <label>Nome Completo *</label>
                        <input type="text" id="motNome" required>
                    </div>
                    <div class="form-group">
                        <label>Telefone *</label>
                        <input type="tel" id="motTelefone" required placeholder="(00) 00000-0000">
                    </div>
                    <div class="form-group">
                        <label>Tipo de Documento *</label>
                        <select id="motTipoDoc" required>
                            <option value="CNH">CNH</option>
                            <option value="CPF">CPF</option>
                            <option value="RG">RG</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Número do Documento *</label>
                        <input type="text" id="motDocumento" required>
                    </div>
                </div>
                <div style="margin-top: 20px; text-align: right;">
                    <button type="button" class="btn" onclick="closeModal('modalMotorista')" style="margin-right: 10px;">Cancelar</button>
                    <button type="submit" class="btn btn-primary">💾 Salvar Motorista</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Veículo -->
    <div id="modalVeiculo" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="tituloModalVeiculo">Cadastrar Veículo</h2>
                <button class="close-btn" onclick="closeModal('modalVeiculo')">&times;</button>
            </div>
            <form id="formVeiculo" onsubmit="saveVeiculo(event)">
                <input type="hidden" id="veiculoId">
                <div class="form-grid">
                    <div class="form-group">
                        <label>Tipo de Veículo *</label>
                        <select id="veicTipo" required onchange="setCapacidade()">
                            <option value="">Selecione...</option>
                            <option value="carro">Carro Pequeno (4 pessoas)</option>
                            <option value="ambulancia">Ambulância (4 pessoas)</option>
                            <option value="microonibus">Microônibus (23 pessoas)</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Placa *</label>
                        <input type="text" id="veicPlaca" required placeholder="ABC-1234 ou ABC1D23" style="text-transform: uppercase;">
                    </div>
                    <div class="form-group">
                        <label>Capacidade (auto-preenchido)</label>
                        <input type="number" id="veicCapacidade" readonly style="background: #e9ecef;">
                    </div>
                </div>
                <div style="margin-top: 20px; text-align: right;">
                    <button type="button" class="btn" onclick="closeModal('modalVeiculo')" style="margin-right: 10px;">Cancelar</button>
                    <button type="submit" class="btn btn-primary">💾 Salvar Veículo</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Alocação -->
    <div id="modalAlocacao" class="modal">
        <div class="modal-content" style="max-width: 1000px;">
            <div class="modal-header">
                <h2>Alocar Pacientes para Viagem</h2>
                <button class="close-btn" onclick="closeModal('modalAlocacao')">&times;</button>
            </div>
            <form id="formAlocacao" onsubmit="saveAlocacao(event)">
                <div class="form-grid">
                    <div class="form-group">
                        <label>Data da Viagem *</label>
                        <input type="date" id="viagemData" required onchange="atualizarListaPacientes()">
                    </div>
                    <div class="form-group">
                        <label>Veículo *</label>
                        <select id="viagemVeiculo" required onchange="atualizarLotacao()">
                            <option value="">Selecione...</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Motorista *</label>
                        <select id="viagemMotorista" required>
                            <option value="">Selecione...</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Local de Origem *</label>
                        <input type="text" id="viagemOrigem" value="Almas - TO" required>
                    </div>
                    <div class="form-group">
                        <label>Local de Destino *</label>
                        <input type="text" id="viagemDestino" value="Palmas - TO" required>
                    </div>
                </div>

                <div style="background: #f8f9fa; padding: 15px; border-radius: var(--radius); margin: 15px 0;">
                    <strong>Capacidade do Veículo:</strong>
                    <div class="lotacao-bar">
                        <div class="lotacao-fill" id="lotacaoBar" style="width: 0%">0%</div>
                    </div>
                    <p style="margin-top: 5px; font-size: 12px; color: #666;">
                        Lotação: <span id="lotacaoAtual">0</span> / <span id="lotacaoMaxima">0</span> passageiros
                        <span id="avisoLotacao" style="color: var(--danger); font-weight: bold; display: none; margin-left: 10px;">
                            ⚠️ Capacidade excedida!
                        </span>
                    </p>
                </div>

                <h3 style="margin: 20px 0 10px; color: var(--primary);">Selecionar Pacientes Disponíveis</h3>
                <div id="listaPacientesAlocacao" style="max-height: 300px; overflow-y: auto; border: 1px solid #ddd; border-radius: var(--radius); padding: 10px; background: white;">
                    <p class="empty-state">Selecione uma data para ver os pacientes disponíveis</p>
                </div>

                <div style="margin-top: 20px; text-align: right;">
                    <button type="button" class="btn" onclick="closeModal('modalAlocacao')" style="margin-right: 10px;">Cancelar</button>
                    <button type="submit" class="btn btn-success" id="btnConfirmarViagem">✅ Confirmar Alocação</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal Impressão -->
    <div id="modalImpressao" class="modal">
        <div class="modal-content" style="max-width: 900px;">
            <div class="modal-header no-print">
                <h2>Lista de Transporte - Impressão</h2>
                <button class="close-btn" onclick="closeModal('modalImpressao')">&times;</button>
            </div>
            <div id="conteudoImpressao" class="print-area">
                <!-- Conteúdo gerado via JS -->
            </div>
            <div class="no-print" style="margin-top: 20px; text-align: right;">
                <button class="btn btn-primary" onclick="window.print()">🖨️ Imprimir</button>
                <button class="btn" onclick="closeModal('modalImpressao')">Fechar</button>
            </div>
        </div>
    </div>

    <script>
        // ==================== SISTEMA DE PERSISTÊNCIA ====================
        
        // Chaves do LocalStorage
        const STORAGE_KEYS = {
            pacientes: 'ubs_almas_pacientes',
            motoristas: 'ubs_almas_motoristas',
            veiculos: 'ubs_almas_veiculos',
            viagens: 'ubs_almas_viagens',
            logos: 'ubs_almas_logos',
            lastBackup: 'ubs_almas_lastbackup'
        };

        // Dados em memória
        let dados = {
            pacientes: [],
            motoristas: [],
            veiculos: [],
            viagens: []
        };

        let editandoId = null;

        // ==================== INICIALIZAÇÃO ====================

        document.addEventListener('DOMContentLoaded', function() {
            updateClock();
            setInterval(updateClock, 1000);
            
            // Carregar dados do LocalStorage
            carregarDadosLocalStorage();
            
            // Atualizar interface
            updateStats();
            renderAll();
            
            // Configurar datas padrão
            const hoje = new Date().toISOString().split('T')[0];
            document.getElementById('relDataInicio').value = hoje;
            document.getElementById('relDataFim').value = hoje;
            document.getElementById('pacDataAtendimento').value = hoje;
            document.getElementById('viagemData').value = hoje;
            
            // Carregar logos salvos
            carregarLogos();
            
            console.log('✅ Sistema UBS Almas inicializado com sucesso!');
            console.log('💾 Dados carregados do LocalStorage');
        });

        function updateClock() {
            const now = new Date();
            document.getElementById('clock').textContent = now.toLocaleTimeString('pt-BR');
            document.getElementById('date').textContent = now.toLocaleDateString('pt-BR', { 
                weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' 
            });
        }

        // ==================== FUNÇÕES DE PERSISTÊNCIA ====================

        function salvarDadosLocalStorage() {
            try {
                localStorage.setItem(STORAGE_KEYS.pacientes, JSON.stringify(dados.pacientes));
                localStorage.setItem(STORAGE_KEYS.motoristas, JSON.stringify(dados.motoristas));
                localStorage.setItem(STORAGE_KEYS.veiculos, JSON.stringify(dados.veiculos));
                localStorage.setItem(STORAGE_KEYS.viagens, JSON.stringify(dados.viagens));
                
                const agora = new Date();
                localStorage.setItem(STORAGE_KEYS.lastBackup, agora.toISOString());
                document.getElementById('lastBackup').textContent = agora.toLocaleString('pt-BR');
                
                console.log('💾 Dados salvos no LocalStorage:', agora.toLocaleTimeString('pt-BR'));
                return true;
            } catch (e) {
                console.error('❌ Erro ao salvar dados:', e);
                showAlert('Erro ao salvar dados. O armazenamento pode estar cheio.', 'danger');
                return false;
            }
        }

        function carregarDadosLocalStorage() {
            try {
                const pacientes = localStorage.getItem(STORAGE_KEYS.pacientes);
                const motoristas = localStorage.getItem(STORAGE_KEYS.motoristas);
                const veiculos = localStorage.getItem(STORAGE_KEYS.veiculos);
                const viagens = localStorage.getItem(STORAGE_KEYS.viagens);
                const lastBackup = localStorage.getItem(STORAGE_KEYS.lastBackup);

                if (pacientes) dados.pacientes = JSON.parse(pacientes);
                if (motoristas) dados.motoristas = JSON.parse(motoristas);
                if (veiculos) dados.veiculos = JSON.parse(veiculos);
                if (viagens) dados.viagens = JSON.parse(viagens);
                
                if (lastBackup) {
                    document.getElementById('lastBackup').textContent = new Date(lastBackup).toLocaleString('pt-BR');
                }

                console.log('📊 Dados carregados:');
                console.log(`   - Pacientes: ${dados.pacientes.length}`);
                console.log(`   - Motoristas: ${dados.motoristas.length}`);
                console.log(`   - Veículos: ${dados.veiculos.length}`);
                console.log(`   - Viagens: ${dados.viagens.length}`);
                
                return true;
            } catch (e) {
                console.error('❌ Erro ao carregar dados:', e);
                showAlert('Erro ao carregar dados salvos.', 'danger');
                return false;
            }
        }

        function exportarDados() {
            const dadosCompletos = {
                pacientes: dados.pacientes,
                motoristas: dados.motoristas,
                veiculos: dados.veiculos,
                viagens: dados.viagens,
                dataExportacao: new Date().toISOString(),
                versao: '1.0'
            };
            
            const dataStr = JSON.stringify(dadosCompletos, null, 2);
            const blob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            
            const link = document.createElement('a');
            link.href = url;
            link.download = `backup_ubs_almas_${new Date().toISOString().split('T')[0]}.json`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            
            showAlert('✅ Backup exportado com sucesso! Guarde o arquivo em local seguro.', 'success');
        }

        function importarDados(input) {
            const file = input.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const dadosImportados = JSON.parse(e.target.result);
                    
                    if (confirm(`Tem certeza que deseja importar os dados?\n\nIsso substituirá todos os dados atuais:\n- ${dadosImportados.pacientes?.length || 0} pacientes\n- ${dadosImportados.motoristas?.length || 0} motoristas\n- ${dadosImportados.veiculos?.length || 0} veículos\n- ${dadosImportados.viagens?.length || 0} viagens`)) {
                        
                        dados.pacientes = dadosImportados.pacientes || [];
                        dados.motoristas = dadosImportados.motoristas || [];
                        dados.veiculos = dadosImportados.veiculos || [];
                        dados.viagens = dadosImportados.viagens || [];
                        
                        salvarDadosLocalStorage();
                        renderAll();
                        updateStats();
                        
                        showAlert('✅ Dados importados com sucesso!', 'success');
                    }
                } catch (err) {
                    showAlert('❌ Erro ao importar arquivo. Verifique se é um arquivo JSON válido.', 'danger');
                }
            };
            reader.readAsText(file);
            input.value = ''; // Reset input
        }

        // ==================== NAVEGAÇÃO E INTERFACE ====================

        function showSection(sectionId) {
            document.querySelectorAll('.content-section').forEach(s => s.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
            
            document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
            event.target.classList.add('active');

            // Renderizar conteúdo específico da seção
            if (sectionId === 'pacientes') renderPacientes();
            if (sectionId === 'motoristas') renderMotoristas();
            if (sectionId === 'veiculos') renderVeiculos();
            if (sectionId === 'viagens') renderViagens();
        }

        function openModal(modalId) {
            document.getElementById(modalId).classList.add('active');
            editandoId = null;
            
            // Resetar títulos
            if (modalId === 'modalPaciente') document.getElementById('tituloModalPaciente').textContent = 'Cadastrar Paciente';
            if (modalId === 'modalMotorista') document.getElementById('tituloModalMotorista').textContent = 'Cadastrar Motorista';
            if (modalId === 'modalVeiculo') document.getElementById('tituloModalVeiculo').textContent = 'Cadastrar Veículo';
            
            if (modalId === 'modalAlocacao') {
                carregarSelectsAlocacao();
            }
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('active');
            document.querySelectorAll('form').forEach(f => f.reset());
            document.getElementById('dadosAcompanhante').style.display = 'none';
            document.getElementById('enderecoCasa').style.display = 'none';
            editandoId = null;
        }

        function showAlert(message, type = 'success') {
            const alertId = type === 'success' ? 'alertSuccess' : type === 'warning' ? 'alertWarning' : 'alertDanger';
            const alert = document.getElementById(alertId);
            alert.textContent = message;
            alert.style.display = 'block';
            
            setTimeout(() => {
                alert.style.display = 'none';
            }, 5000);
        }

        function renderAll() {
            renderPacientes();
            renderMotoristas();
            renderVeiculos();
            renderViagens();
        }

        // ==================== FUNÇÕES DE PACIENTES ====================

        function toggleAcompanhante() {
            const temAcomp = document.getElementById('pacTemAcompanhante').checked;
            document.getElementById('dadosAcompanhante').style.display = temAcomp ? 'block' : 'none';
            
            const campos = ['acompNome', 'acompTipoDoc', 'acompDocumento', 'acompTelefone', 'acompNascimento'];
            campos.forEach(id => {
                document.getElementById(id).required = temAcomp;
            });
        }

        function toggleEndereco() {
            const buscar = document.getElementById('pacBuscarCasa').checked;
            document.getElementById('enderecoCasa').style.display = buscar ? 'grid' : 'none';
            document.getElementById('pacEndereco').required = buscar;
        }

        function savePaciente(e) {
            e.preventDefault();
            
            const paciente = {
                id: editandoId || Date.now(),
                nome: document.getElementById('pacNome').value.trim(),
                tipoDoc: document.getElementById('pacTipoDoc').value,
                documento: document.getElementById('pacDocumento').value.trim(),
                telefone: document.getElementById('pacTelefone').value.trim(),
                nascimento: document.getElementById('pacNascimento').value,
                local: document.getElementById('pacLocal').value.trim(),
                horario: document.getElementById('pacHorario').value,
                procedimento: document.getElementById('pacProcedimento').value.trim(),
                tipoViagem: document.getElementById('pacTipoViagem').value,
                dataAtendimento: document.getElementById('pacDataAtendimento').value,
                buscarCasa: document.getElementById('pacBuscarCasa').checked,
                endereco: document.getElementById('pacEndereco').value.trim(),
                temAcompanhante: document.getElementById('pacTemAcompanhante').checked,
                acompanhante: null,
                dataCadastro: editandoId ? 
                    dados.pacientes.find(p => p.id === editandoId)?.dataCadastro || new Date().toISOString() 
                    : new Date().toISOString()
            };

            if (paciente.temAcompanhante) {
                paciente.acompanhante = {
                    nome: document.getElementById('acompNome').value.trim(),
                    tipoDoc: document.getElementById('acompTipoDoc').value,
                    documento: document.getElementById('acompDocumento').value.trim(),
                    telefone: document.getElementById('acompTelefone').value.trim(),
                    nascimento: document.getElementById('acompNascimento').value
                };
            }

            if (editandoId) {
                const index = dados.pacientes.findIndex(p => p.id === editandoId);
                dados.pacientes[index] = paciente;
                showAlert('✅ Paciente atualizado com sucesso!');
            } else {
                dados.pacientes.push(paciente);
                showAlert('✅ Paciente cadastrado com sucesso!');
            }

            salvarDadosLocalStorage();
            closeModal('modalPaciente');
            renderPacientes();
            updateStats();
        }

        function renderPacientes() {
            const tbody = document.querySelector('#tablePacientes tbody');
            tbody.innerHTML = '';

            if (dados.pacientes.length === 0) {
                document.getElementById('pacientesContainer').innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">👥</div>
                        <h3>Nenhum paciente cadastrado</h3>
                        <p>Clique em "Novo Paciente" para começar</p>
                    </div>
                `;
                return;
            }

            // Recriar tabela se estiver vazia
            if (!document.querySelector('#tablePacientes')) {
                document.getElementById('pacientesContainer').innerHTML = `
                    <table id="tablePacientes">
                        <thead>
                            <tr>
                                <th>Nome</th>
                                <th>Documento</th>
                                <th>Telefone</th>
                                <th>Local de Atendimento</th>
                                <th>Data</th>
                                <th>Tipo</th>
                                <th>Acompanhante</th>
                                <th>Ações</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                `;
            }

            const tbodyNew = document.querySelector('#tablePacientes tbody');
            
            // Ordenar por data de atendimento (mais recente primeiro)
            const pacientesOrdenados = [...dados.pacientes].sort((a, b) => 
                new Date(b.dataAtendimento) - new Date(a.dataAtendimento)
            );

            pacientesOrdenados.forEach(p => {
                const tr = document.createElement('tr');
                const tipoClass = p.tipoViagem === 'ida' ? 'trip-ida' : 
                                 p.tipoViagem === 'volta' ? 'trip-volta' : 'trip-ida-volta';
                const tipoText = p.tipoViagem === 'ida' ? 'Só Ida' : 
                                p.tipoViagem === 'volta' ? 'Só Volta' : 'Ida e Volta';
                
                tr.innerHTML = `
                    <td><strong>${p.nome}</strong></td>
                    <td>${p.documento} <span class="badge badge-info">${p.tipoDoc}</span></td>
                    <td>${p.telefone}</td>
                    <td>${p.local}<br><small>${p.horario}</small></td>
                    <td>${new Date(p.dataAtendimento).toLocaleDateString('pt-BR')}</td>
                    <td><span class="trip-type ${tipoClass}">${tipoText}</span></td>
                    <td>${p.temAcompanhante ? '<span class="badge badge-success">Sim</span>' : '<span class="badge badge-info">Não</span>'}</td>
                    <td class="action-btns">
                        <button class="btn btn-warning btn-icon" onclick="editPaciente(${p.id})" title="Editar">✏️</button>
                        <button class="btn btn-danger btn-icon" onclick="deletePaciente(${p.id})" title="Excluir">🗑️</button>
                    </td>
                `;
                tbodyNew.appendChild(tr);
            });
        }

        function editPaciente(id) {
            const p = dados.pacientes.find(p => p.id === id);
            if (!p) return;

            editandoId = id;
            document.getElementById('tituloModalPaciente').textContent = 'Editar Paciente';
            
            document.getElementById('pacNome').value = p.nome;
            document.getElementById('pacTipoDoc').value = p.tipoDoc;
            document.getElementById('pacDocumento').value = p.documento;
            document.getElementById('pacTelefone').value = p.telefone;
            document.getElementById('pacNascimento').value = p.nascimento;
            document.getElementById('pacLocal').value = p.local;
            document.getElementById('pacHorario').value = p.horario;
            document.getElementById('pacProcedimento').value = p.procedimento;
            document.getElementById('pacTipoViagem').value = p.tipoViagem;
            document.getElementById('pacDataAtendimento').value = p.dataAtendimento;
            document.getElementById('pacBuscarCasa').checked = p.buscarCasa;
            document.getElementById('pacEndereco').value = p.endereco || '';
            document.getElementById('pacTemAcompanhante').checked = p.temAcompanhante;

            toggleEndereco();
            toggleAcompanhante();

            if (p.temAcompanhante && p.acompanhante) {
                document.getElementById('acompNome').value = p.acompanhante.nome;
                document.getElementById('acompTipoDoc').value = p.acompanhante.tipoDoc;
                document.getElementById('acompDocumento').value = p.acompanhante.documento;
                document.getElementById('acompTelefone').value = p.acompanhante.telefone;
                document.getElementById('acompNascimento').value = p.acompanhante.nascimento;
            }

            openModal('modalPaciente');
        }

        function deletePaciente(id) {
            if (confirm('⚠️ Tem certeza que deseja excluir este paciente?\n\nEsta ação não pode ser desfeita.')) {
                dados.pacientes = dados.pacientes.filter(p => p.id !== id);
                salvarDadosLocalStorage();
                renderPacientes();
                updateStats();
                showAlert('Paciente excluído com sucesso!');
            }
        }

        function filterPacientes() {
            const search = document.getElementById('searchPaciente').value.toLowerCase();
            const tipo = document.getElementById('filterTipo').value;
            
            const rows = document.querySelectorAll('#tablePacientes tbody tr');
            let visibleCount = 0;
            
            rows.forEach(row => {
                const text = row.textContent.toLowerCase();
                const tipoText = row.querySelector('.trip-type')?.textContent.toLowerCase() || '';
                
                const matchSearch = text.includes(search);
                const matchTipo = !tipo || 
                    (tipo === 'ida' && tipoText.includes('ida') && !tipoText.includes('volta')) ||
                    (tipo === 'volta' && tipoText.includes('volta') && !tipoText.includes('ida')) ||
                    (tipo === 'ida-volta' && tipoText.includes('ida') && tipoText.includes('volta'));
                
                const visible = matchSearch && matchTipo;
                row.style.display = visible ? '' : 'none';
                if (visible) visibleCount++;
            });
            
            if (visibleCount === 0 && dados.pacientes.length > 0) {
                showAlert('Nenhum paciente encontrado com estes filtros.', 'warning');
            }
        }

        function limparFiltrosPacientes() {
            document.getElementById('searchPaciente').value = '';
            document.getElementById('filterTipo').value = '';
            renderPacientes();
        }

        // ==================== FUNÇÕES DE MOTORISTAS ====================

        function saveMotorista(e) {
            e.preventDefault();
            
            const motorista = {
                id: editandoId || Date.now(),
                nome: document.getElementById('motNome').value.trim(),
                telefone: document.getElementById('motTelefone').value.trim(),
                tipoDoc: document.getElementById('motTipoDoc').value,
                documento: document.getElementById('motDocumento').value.trim(),
                ativo: true
            };

            if (editandoId) {
                const index = dados.motoristas.findIndex(m => m.id === editandoId);
                dados.motoristas[index] = motorista;
                showAlert('✅ Motorista atualizado com sucesso!');
            } else {
                dados.motoristas.push(motorista);
                showAlert('✅ Motorista cadastrado com sucesso!');
            }

            salvarDadosLocalStorage();
            closeModal('modalMotorista');
            renderMotoristas();
            updateStats();
        }

        function renderMotoristas() {
            const container = document.getElementById('motoristasContainer');
            
            if (dados.motoristas.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">🚗</div>
                        <h3>Nenhum motorista cadastrado</h3>
                        <p>Clique em "Novo Motorista" para começar</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = `
                <table id="tableMotoristas">
                    <thead>
                        <tr>
                            <th>Nome Completo</th>
                            <th>Telefone</th>
                            <th>Documento</th>
                            <th>Tipo Doc</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            `;

            const tbody = document.querySelector('#tableMotoristas tbody');
            
            dados.motoristas.sort((a, b) => a.nome.localeCompare(b.nome)).forEach(m => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td><strong>${m.nome}</strong></td>
                    <td>${m.telefone}</td>
                    <td>${m.documento}</td>
                    <td><span class="badge badge-info">${m.tipoDoc}</span></td>
                    <td><span class="badge badge-success">Ativo</span></td>
                    <td class="action-btns">
                        <button class="btn btn-warning btn-icon" onclick="editMotorista(${m.id})" title="Editar">✏️</button>
                        <button class="btn btn-danger btn-icon" onclick="deleteMotorista(${m.id})" title="Excluir">🗑️</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function editMotorista(id) {
            const m = dados.motoristas.find(m => m.id === id);
            if (!m) return;

            editandoId = id;
            document.getElementById('tituloModalMotorista').textContent = 'Editar Motorista';
            document.getElementById('motNome').value = m.nome;
            document.getElementById('motTelefone').value = m.telefone;
            document.getElementById('motTipoDoc').value = m.tipoDoc;
            document.getElementById('motDocumento').value = m.documento;
            
            openModal('modalMotorista');
        }

        function deleteMotorista(id) {
            if (confirm('⚠️ Tem certeza que deseja excluir este motorista?')) {
                dados.motoristas = dados.motoristas.filter(m => m.id !== id);
                salvarDadosLocalStorage();
                renderMotoristas();
                updateStats();
                showAlert('Motorista excluído com sucesso!');
            }
        }

        // ==================== FUNÇÕES DE VEÍCULOS ====================

        function setCapacidade() {
            const tipo = document.getElementById('veicTipo').value;
            const capacidades = { carro: 4, ambulancia: 4, microonibus: 23 };
            document.getElementById('veicCapacidade').value = capacidades[tipo] || '';
        }

        function saveVeiculo(e) {
            e.preventDefault();
            
            const veiculo = {
                id: editandoId || Date.now(),
                tipo: document.getElementById('veicTipo').value,
                placa: document.getElementById('veicPlaca').value.toUpperCase().trim(),
                capacidade: parseInt(document.getElementById('veicCapacidade').value),
                ocupacao: 0,
                disponivel: true
            };

            // Verificar se placa já existe (exceto se estiver editando o mesmo)
            const placaExiste = dados.veiculos.some(v => 
                v.placa === veiculo.placa && v.id !== editandoId
            );
            
            if (placaExiste) {
                showAlert('❌ Esta placa já está cadastrada!', 'danger');
                return;
            }

            if (editandoId) {
                const index = dados.veiculos.findIndex(v => v.id === editandoId);
                // Manter ocupação atual se estiver editando
                veiculo.ocupacao = dados.veiculos[index].ocupacao;
                dados.veiculos[index] = veiculo;
                showAlert('✅ Veículo atualizado com sucesso!');
            } else {
                dados.veiculos.push(veiculo);
                showAlert('✅ Veículo cadastrado com sucesso!');
            }

            salvarDadosLocalStorage();
            closeModal('modalVeiculo');
            renderVeiculos();
            updateStats();
        }

        function renderVeiculos() {
            const container = document.getElementById('veiculosContainer');
            
            if (dados.veiculos.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">🚌</div>
                        <h3>Nenhum veículo cadastrado</h3>
                        <p>Clique em "Novo Veículo" para começar</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = `
                <table id="tableVeiculos">
                    <thead>
                        <tr>
                            <th>Tipo</th>
                            <th>Placa</th>
                            <th>Capacidade</th>
                            <th>Lotação Atual</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            `;

            const tbody = document.querySelector('#tableVeiculos tbody');
            
            dados.veiculos.forEach(v => {
                const tr = document.createElement('tr');
                const tipoText = v.tipo === 'carro' ? 'Carro Pequeno' : 
                                v.tipo === 'ambulancia' ? 'Ambulância' : 'Microônibus';
                
                const percentual = (v.ocupacao / v.capacidade) * 100;
                const statusClass = percentual >= 100 ? 'badge-danger' : percentual > 80 ? 'badge-warning' : 'badge-success';
                const statusText = percentual >= 100 ? 'Lotado' : percentual > 80 ? 'Quase Lotado' : 'Disponível';
                
                tr.innerHTML = `
                    <td>${tipoText}</td>
                    <td><strong>${v.placa}</strong></td>
                    <td>${v.capacidade} pessoas</td>
                    <td>
                        <div class="lotacao-bar" style="height: 20px; width: 150px;">
                            <div class="lotacao-fill ${percentual > 80 ? 'warning' : ''} ${percentual >= 100 ? 'danger' : ''}" 
                                 style="width: ${Math.min(percentual, 100)}%">
                                ${v.ocupacao}/${v.capacidade}
                            </div>
                        </div>
                    </td>
                    <td><span class="badge ${statusClass}">${statusText}</span></td>
                    <td class="action-btns">
                        <button class="btn btn-warning btn-icon" onclick="editVeiculo(${v.id})" title="Editar">✏️</button>
                        <button class="btn btn-danger btn-icon" onclick="deleteVeiculo(${v.id})" title="Excluir">🗑️</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function editVeiculo(id) {
            const v = dados.veiculos.find(v => v.id === id);
            if (!v) return;

            editandoId = id;
            document.getElementById('tituloModalVeiculo').textContent = 'Editar Veículo';
            document.getElementById('veicTipo').value = v.tipo;
            document.getElementById('veicPlaca').value = v.placa;
            document.getElementById('veicCapacidade').value = v.capacidade;
            
            openModal('modalVeiculo');
        }

        function deleteVeiculo(id) {
            const veiculo = dados.veiculos.find(v => v.id === id);
            if (veiculo && veiculo.ocupacao > 0) {
                showAlert('❌ Não é possível excluir veículo que está em uso em viagens!', 'danger');
                return;
            }
            
            if (confirm('⚠️ Tem certeza que deseja excluir este veículo?')) {
                dados.veiculos = dados.veiculos.filter(v => v.id !== id);
                salvarDadosLocalStorage();
                renderVeiculos();
                updateStats();
                showAlert('Veículo excluído com sucesso!');
            }
        }

        // ==================== FUNÇÕES DE ALOCAÇÃO/VIAGENS ====================

        function carregarSelectsAlocacao() {
            const selectVeiculo = document.getElementById('viagemVeiculo');
            const selectMotorista = document.getElementById('viagemMotorista');
            
            selectVeiculo.innerHTML = '<option value="">Selecione...</option>';
            selectMotorista.innerHTML = '<option value="">Selecione...</option>';
            
            // Mostrar apenas veículos com capacidade disponível
            dados.veiculos.forEach(v => {
                if (v.ocupacao < v.capacidade) {
                    const option = document.createElement('option');
                    option.value = v.id;
                    option.textContent = `${v.placa} - ${v.tipo === 'carro' ? 'Carro' : v.tipo === 'ambulancia' ? 'Ambulância' : 'Microônibus'} (Disp: ${v.capacidade - v.ocupacao})`;
                    selectVeiculo.appendChild(option);
                }
            });
            
            dados.motoristas.forEach(m => {
                const option = document.createElement('option');
                option.value = m.id;
                option.textContent = m.nome;
                selectMotorista.appendChild(option);
            });
            
            atualizarListaPacientes();
        }

        function atualizarListaPacientes() {
            const dataSelecionada = document.getElementById('viagemData').value;
            const container = document.getElementById('listaPacientesAlocacao');
            
            if (!dataSelecionada) {
                container.innerHTML = '<p class="empty-state">Selecione uma data para ver os pacientes disponíveis</p>';
                return;
            }
            
            // Filtrar pacientes não alocados para esta data
            const pacientesDisponiveis = dados.pacientes.filter(p => {
                const jaAlocado = dados.viagens.some(v => 
                    v.data === dataSelecionada && 
                    v.pacientes.includes(p.id)
                );
                return p.dataAtendimento === dataSelecionada && !jaAlocado;
            });
            
            if (pacientesDisponiveis.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">📅</div>
                        <p>Nenhum paciente disponível para esta data.</p>
                        <small>Cadastre pacientes com data de atendimento para ${new Date(dataSelecionada).toLocaleDateString('pt-BR')}</small>
                    </div>
                `;
                return;
            }
            
            container.innerHTML = '';
            pacientesDisponiveis.forEach(p => {
                const div = document.createElement('div');
                div.style.cssText = 'padding: 10px; border-bottom: 1px solid #eee; display: flex; align-items: center; gap: 10px;';
                
                const ocupacao = p.temAcompanhante ? 2 : 1;
                
                div.innerHTML = `
                    <input type="checkbox" id="pac_aloc_${p.id}" value="${p.id}" data-ocupacao="${ocupacao}" 
                           onchange="atualizarLotacao()" style="width: 20px; height: 20px;">
                    <label for="pac_aloc_${p.id}" style="flex: 1; cursor: pointer; margin: 0;">
                        <strong>${p.nome}</strong> 
                        ${p.temAcompanhante ? '<span class="badge badge-info">+ Acompanhante (2 lugares)</span>' : '<span class="badge badge-success">1 lugar</span>'}
                        <br><small>📍 ${p.local} | 🕐 ${p.horario} | 🏥 ${p.procedimento}</small>
                        <br><small class="trip-type ${p.tipoViagem === 'ida' ? 'trip-ida' : p.tipoViagem === 'volta' ? 'trip-volta' : 'trip-ida-volta'}">
                            ${p.tipoViagem === 'ida' ? 'Só Ida' : p.tipoViagem === 'volta' ? 'Só Volta' : 'Ida e Volta'}
                        </small>
                    </label>
                `;
                container.appendChild(div);
            });
        }

        function atualizarLotacao() {
            const veiculoId = document.getElementById('viagemVeiculo').value;
            const btnConfirmar = document.getElementById('btnConfirmarViagem');
            
            if (!veiculoId) {
                document.getElementById('lotacaoBar').style.width = '0%';
                document.getElementById('lotacaoBar').textContent = '0%';
                document.getElementById('lotacaoAtual').textContent = '0';
                document.getElementById('lotacaoMaxima').textContent = '0';
                return;
            }
            
            const veiculo = dados.veiculos.find(v => v.id == veiculoId);
            if (!veiculo) return;
            
            let ocupacaoSelecionada = 0;
            document.querySelectorAll('#listaPacientesAlocacao input[type="checkbox"]:checked').forEach(cb => {
                ocupacaoSelecionada += parseInt(cb.dataset.ocupacao);
            });
            
            const ocupacaoTotal = veiculo.ocupacao + ocupacaoSelecionada;
            const percentual = (ocupacaoTotal / veiculo.capacidade) * 100;
            const barra = document.getElementById('lotacaoBar');
            const aviso = document.getElementById('avisoLotacao');
            
            barra.style.width = Math.min(percentual, 100) + '%';
            barra.textContent = Math.round(percentual) + '%';
            
            // Remover classes anteriores
            barra.classList.remove('warning', 'danger');
            
            if (percentual > 100) {
                barra.classList.add('danger');
                aviso.style.display = 'inline';
                btnConfirmar.disabled = true;
                btnConfirmar.style.opacity = '0.5';
                showAlert('⚠️ Capacidade do veículo excedida! Remova alguns pacientes.', 'warning');
            } else if (percentual > 80) {
                barra.classList.add('warning');
                aviso.style.display = 'none';
                btnConfirmar.disabled = false;
                btnConfirmar.style.opacity = '1';
            } else {
                aviso.style.display = 'none';
                btnConfirmar.disabled = false;
                btnConfirmar.style.opacity = '1';
            }
            
            document.getElementById('lotacaoAtual').textContent = ocupacaoTotal;
            document.getElementById('lotacaoMaxima').textContent = veiculo.capacidade;
        }

        function saveAlocacao(e) {
            e.preventDefault();
            
            const veiculoId = parseInt(document.getElementById('viagemVeiculo').value);
            const veiculo = dados.veiculos.find(v => v.id === veiculoId);
            
            const pacientesSelecionados = [];
            let ocupacaoTotal = 0;
            
            document.querySelectorAll('#listaPacientesAlocacao input[type="checkbox"]:checked').forEach(cb => {
                const paciente = dados.pacientes.find(p => p.id == cb.value);
                pacientesSelecionados.push(parseInt(cb.value));
                ocupacaoTotal += parseInt(cb.dataset.ocupacao);
            });
            
            if (pacientesSelecionados.length === 0) {
                showAlert('❌ Selecione pelo menos um paciente!', 'danger');
                return;
            }
            
            if (veiculo.ocupacao + ocupacaoTotal > veiculo.capacidade) {
                showAlert('❌ Número de passageiros excede a capacidade do veículo!', 'danger');
                return;
            }
            
            const viagem = {
                id: Date.now(),
                data: document.getElementById('viagemData').value,
                veiculoId: veiculoId,
                motoristaId: parseInt(document.getElementById('viagemMotorista').value),
                origem: document.getElementById('viagemOrigem').value.trim(),
                destino: document.getElementById('viagemDestino').value.trim(),
                pacientes: pacientesSelecionados,
                ocupacao: ocupacaoTotal,
                status: 'agendada',
                dataCriacao: new Date().toISOString()
            };
            
            dados.viagens.push(viagem);
            
            // Atualizar ocupação do veículo
            veiculo.ocupacao += ocupacaoTotal;
            
            salvarDadosLocalStorage();
            showAlert(`✅ Viagem alocada com sucesso! ${ocupacaoTotal} passageiros no veículo.`);
            closeModal('modalAlocacao');
            renderViagens();
            updateStats();
        }

        function renderViagens() {
            const container = document.getElementById('listaViagens');
            
            if (dados.viagens.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">🗺️</div>
                        <h3>Nenhuma viagem cadastrada</h3>
                        <p>Clique em "Nova Alocação" para organizar o transporte</p>
                    </div>
                `;
                return;
            }
            
            container.innerHTML = '';
            
            // Ordenar por data (mais recente primeiro)
            const viagensOrdenadas = [...dados.viagens].sort((a, b) => new Date(b.data) - new Date(a.data));
            
            viagensOrdenadas.forEach(v => {
                const veiculo = dados.veiculos.find(ve => ve.id === v.veiculoId);
                const motorista = dados.motoristas.find(m => m.id === v.motoristaId);
                
                const card = document.createElement('div');
                card.style.cssText = 'background: #f8f9fa; border-radius: var(--radius); padding: 20px; margin-bottom: 15px; border-left: 4px solid var(--primary); box-shadow: 0 2px 5px rgba(0,0,0,0.1);';
                
                let pacientesHtml = '';
                v.pacientes.forEach(pid => {
                    const p = dados.pacientes.find(pa => pa.id === pid);
                    if (p) {
                        pacientesHtml += `
                            <div style="padding: 10px; background: white; margin: 8px 0; border-radius: 4px; border-left: 3px solid var(--secondary);">
                                <div style="display: flex; justify-content: space-between; align-items: start;">
                                    <div>
                                        <strong>${p.nome}</strong> 
                                        ${p.temAcompanhante ? `<br><small style="color: var(--secondary);">👤 Acompanhante: ${p.acompanhante.nome}</small>` : ''}
                                        <br><small>📍 ${p.local} | 🕐 ${p.horario} | 🏥 ${p.procedimento}</small>
                                    </div>
                                    <span class="trip-type ${p.tipoViagem === 'ida' ? 'trip-ida' : p.tipoViagem === 'volta' ? 'trip-volta' : 'trip-ida-volta'}" style="margin-left: 10px;">
                                        ${p.tipoViagem === 'ida' ? 'Só Ida' : p.tipoViagem === 'volta' ? 'Só Volta' : 'Ida e Volta'}
                                    </span>
                                </div>
                                ${p.buscarCasa ? `<br><small style="color: var(--warning);">🏠 Buscar em casa: ${p.endereco}</small>` : ''}
                            </div>
                        `;
                    }
                });
                
                const isPast = new Date(v.data) < new Date().setHours(0,0,0,0);
                
                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: start; margin-bottom: 15px; flex-wrap: wrap; gap: 10px;">
                        <div>
                            <h3 style="color: var(--primary); margin-bottom: 5px; display: flex; align-items: center; gap: 10px;">
                                🚐 ${veiculo ? veiculo.placa : 'N/A'} 
                                <span class="vehicle-capacity">
                                    ${v.ocupacao}/${veiculo ? veiculo.capacidade : '?'} lugares
                                </span>
                                ${isPast ? '<span class="badge badge-info">Realizada</span>' : '<span class="badge badge-success">Agendada</span>'}
                            </h3>
                            <p style="color: #666; font-size: 14px;">
                                📅 <strong>${new Date(v.data).toLocaleDateString('pt-BR')}</strong> | 
                                👤 ${motorista ? motorista.nome : 'N/A'} |
                                🛣️ ${v.origem} → ${v.destino}
                            </p>
                        </div>
                        <div class="action-btns">
                            <button class="btn btn-primary btn-icon" onclick="imprimirLista(${v.id})" title="Imprimir Lista">🖨️ Imprimir</button>
                            <button class="btn btn-danger btn-icon" onclick="cancelarViagem(${v.id})" title="Cancelar Viagem">❌ Cancelar</button>
                        </div>
                    </div>
                    <div style="margin-top: 15px;">
                        <strong style="color: #555; font-size: 14px; text-transform: uppercase; letter-spacing: 0.5px;">Pacientes (${v.pacientes.length}):</strong>
                        ${pacientesHtml}
                    </div>
                `;
                
                container.appendChild(card);
            });
        }

        function imprimirLista(viagemId) {
            const v = dados.viagens.find(vi => vi.id === viagemId);
            if (!v) return;
            
            const veiculo = dados.veiculos.find(ve => ve.id === v.veiculoId);
            const motorista = dados.motoristas.find(m => m.id === v.motoristaId);
            
            // Carregar logos do localStorage
            const logos = JSON.parse(localStorage.getItem(STORAGE_KEYS.logos) || '{}');
            
            let listaHtml = `
                <div class="print-header">
                    ${logos.prefeitura ? `<img src="${logos.prefeitura}" style="max-height: 80px; margin-bottom: 10px;"><br>` : ''}
                    <h1>PREFEITURA MUNICIPAL DE ALMAS - TO</h1>
                    <h2>Secretaria Municipal de Saúde</h2>
                    ${logos.saude ? `<img src="${logos.saude}" style="max-height: 60px; margin: 10px 0;"><br>` : ''}
                    <h3>Lista de Transporte de Pacientes</h3>
                    <p><strong>Data:</strong> ${new Date(v.data).toLocaleDateString('pt-BR')}</p>
                </div>
                
                <div style="margin-bottom: 20px; padding: 15px; background: #f8f9fa; border-radius: 5px;">
                    <table style="width: 100%; border: none;">
                        <tr>
                            <td style="border: none; padding: 5px;"><strong>Motorista:</strong> ${motorista ? motorista.nome : 'N/A'}</td>
                            <td style="border: none; padding: 5px;"><strong>Telefone:</strong> ${motorista ? motorista.telefone : 'N/A'}</td>
                        </tr>
                        <tr>
                            <td style="border: none; padding: 5px;"><strong>Veículo:</strong> ${veiculo ? veiculo.placa : 'N/A'} (${veiculo ? (veiculo.tipo === 'carro' ? 'Carro Pequeno' : veiculo.tipo === 'ambulancia' ? 'Ambulância' : 'Microônibus') : 'N/A'})</td>
                            <td style="border: none; padding: 5px;"><strong>Capacidade:</strong> ${veiculo ? veiculo.capacidade : '?'} pessoas</td>
                        </tr>
                        <tr>
                            <td style="border: none; padding: 5px;" colspan="2"><strong>Rota:</strong> ${v.origem} → ${v.destino}</td>
                        </tr>
                    </table>
                </div>
                
                <table class="print-table">
                    <thead>
                        <tr style="background: #0066cc; color: white;">
                            <th style="width: 5%;">Nº</th>
                            <th style="width: 20%;">Paciente</th>
                            <th style="width: 15%;">Documento</th>
                            <th style="width: 12%;">Telefone</th>
                            <th style="width: 18%;">Local/Horário</th>
                            <th style="width: 15%;">Procedimento</th>
                            <th style="width: 10%;">Tipo</th>
                            <th style="width: 15%;">Acompanhante</th>
                        </tr>
                    </thead>
                    <tbody>
            `;
            
            v.pacientes.forEach((pid, index) => {
                const p = dados.pacientes.find(pa => pa.id === pid);
                if (p) {
                    listaHtml += `
                        <tr>
                            <td style="text-align: center;">${index + 1}</td>
                            <td><strong>${p.nome}</strong><br><small>${new Date(p.nascimento).toLocaleDateString('pt-BR')}</small></td>
                            <td>${p.documento}<br><small>(${p.tipoDoc})</small></td>
                            <td>${p.telefone}</td>
                            <td>${p.local}<br><strong>${p.horario}</strong></td>
                            <td>${p.procedimento}</td>
                            <td style="text-align: center;">${p.tipoViagem === 'ida' ? 'Só Ida' : p.tipoViagem === 'volta' ? 'Só Volta' : 'Ida e Volta'}</td>
                            <td>${p.temAcompanhante ? `<strong>${p.acompanhante.nome}</strong><br><small>${p.acompanhante.documento}</small>` : 'Não'}</td>
                        </tr>
                    `;
                }
            });
            
            listaHtml += `
                    </tbody>
                </table>
                
                <div style="margin-top: 30px; padding: 15px; background: #fff3cd; border: 1px solid #ffc107; border-radius: 5px;">
                    <strong>Observações:</strong>
                    <ul style="margin: 5px 0 0 20px;">
                        <li>Total de passageiros: <strong>${v.ocupacao} pessoas</strong> (incluindo acompanhantes)</li>
                        <li>Motorista deve assinar a lista ao iniciar o trajeto</li>
                        <li>Pacientes devem estar no local de embarque com 15 minutos de antecedência</li>
                    </ul>
                </div>
                
                <div style="margin-top: 40px; display: flex; justify-content: space-between;">
                    <div style="text-align: center; width: 250px;">
                        <div style="border-top: 2px solid #333; padding-top: 10px; margin-top: 50px;">
                            <strong>Assinatura do Motorista</strong><br>
                            <small>${motorista ? motorista.nome : ''}</small>
                        </div>
                    </div>
                    <div style="text-align: center; width: 250px;">
                        <div style="border-top: 2px solid #333; padding-top: 10px; margin-top: 50px;">
                            <strong>Assinatura Responsável UBS</strong><br>
                            <small>Almas - TO, ${new Date().toLocaleDateString('pt-BR')}</small>
                        </div>
                    </div>
                </div>
                
                <div style="margin-top: 30px; text-align: center; font-size: 11px; color: #666; border-top: 1px solid #ddd; padding-top: 10px;">
                    Sistema de Transporte de Pacientes - UBS Almas/TO<br>
                    Documento gerado em ${new Date().toLocaleString('pt-BR')}
                </div>
            `;
            
            document.getElementById('conteudoImpressao').innerHTML = listaHtml;
            openModal('modalImpressao');
        }

        function cancelarViagem(id) {
            if (confirm('⚠️ Tem certeza que deseja cancelar esta viagem?\n\nOs pacientes voltarão a ficar disponíveis para nova alocação.')) {
                const index = dados.viagens.findIndex(v => v.id === id);
                if (index > -1) {
                    const viagem = dados.viagens[index];
                    
                    // Liberar ocupação do veículo
                    const veiculo = dados.veiculos.find(v => v.id === viagem.veiculoId);
                    if (veiculo) {
                        veiculo.ocupacao -= viagem.ocupacao;
                        if (veiculo.ocupacao < 0) veiculo.ocupacao = 0;
                    }
                    
                    dados.viagens.splice(index, 1);
                    salvarDadosLocalStorage();
                    renderViagens();
                    updateStats();
                    showAlert('✅ Viagem cancelada com sucesso!');
                }
            }
        }

        // ==================== RELATÓRIOS ====================

        function gerarRelatorio() {
            const tipo = document.getElementById('tipoRelatorio').value;
            const dataInicio = document.getElementById('relDataInicio').value;
            const dataFim = document.getElementById('relDataFim').value;
            const container = document.getElementById('resultadoRelatorio');
            
            if (!dataInicio || !dataFim) {
                showAlert('❌ Selecione as datas inicial e final!', 'danger');
                return;
            }
            
            if (new Date(dataInicio) > new Date(dataFim)) {
                showAlert('❌ Data inicial não pode ser maior que data final!', 'danger');
                return;
            }
            
            let html = `
                <div style="background: white; padding: 20px; border-radius: var(--radius); box-shadow: var(--shadow);">
                    <div style="border-bottom: 2px solid var(--primary); padding-bottom: 15px; margin-bottom: 20px;">
                        <h3 style="color: var(--primary); margin-bottom: 5px;">📊 Relatório: ${tipo.charAt(0).toUpperCase() + tipo.slice(1)}</h3>
                        <p style="color: #666; margin: 0;">Período: ${new Date(dataInicio).toLocaleDateString('pt-BR')} a ${new Date(dataFim).toLocaleDateString('pt-BR')}</p>
                    </div>
            `;
            
            // Filtrar viagens por período
            const viagensPeriodo = dados.viagens.filter(v => v.data >= dataInicio && v.data <= dataFim);
            
            switch(tipo) {
                case 'pacientes':
                    const pacientesAtendidos = new Set();
                    viagensPeriodo.forEach(v => v.pacientes.forEach(p => pacientesAtendidos.add(p)));
                    
                    html += `
                        <div class="stats-grid" style="margin-bottom: 20px;">
                            <div class="stat-card">
                                <h3>Total de Pacientes Atendidos</h3>
                                <div class="number">${pacientesAtendidos.size}</div>
                            </div>
                            <div class="stat-card" style="background: linear-gradient(135deg, var(--secondary), #008f5a);">
                                <h3>Total de Viagens</h3>
                                <div class="number">${viagensPeriodo.length}</div>
                            </div>
                        </div>
                    `;
                    
                    if (pacientesAtendidos.size > 0) {
                        html += `<table class="print-table"><thead><tr><th>Nome</th><th>Documento</th><th>Telefone</th><th>Viagens Realizadas</th><th>Última Viagem</th></tr></thead><tbody>`;
                        
                        Array.from(pacientesAtendidos).forEach(pid => {
                            const p = dados.pacientes.find(pa => pa.id === pid);
                            if (p) {
                                const viagensPaciente = viagensPeriodo.filter(v => v.pacientes.includes(pid));
                                const ultimaViagem = viagensPaciente.sort((a,b) => new Date(b.data) - new Date(a.data))[0];
                                html += `
                                    <tr>
                                        <td><strong>${p.nome}</strong></td>
                                        <td>${p.documento} (${p.tipoDoc})</td>
                                        <td>${p.telefone}</td>
                                        <td style="text-align: center;">${viagensPaciente.length}</td>
                                        <td>${new Date(ultimaViagem.data).toLocaleDateString('pt-BR')}</td>
                                    </tr>
                                `;
                            }
                        });
                        html += `</tbody></table>`;
                    } else {
                        html += `<p class="empty-state">Nenhum paciente atendido neste período.</p>`;
                    }
                    break;
                    
                case 'atendimentos':
                    const atendimentosPorLocal = {};
                    viagensPeriodo.forEach(v => {
                        v.pacientes.forEach(pid => {
                            const p = dados.pacientes.find(pa => pa.id === pid);
                            if (p) {
                                if (!atendimentosPorLocal[p.local]) {
                                    atendimentosPorLocal[p.local] = 0;
                                }
                                atendimentosPorLocal[p.local]++;
                            }
                        });
                    });
                    
                    html += `<h4 style="margin-bottom: 15px;">Atendimentos por Local</h4>`;
                    
                    if (Object.keys(atendimentosPorLocal).length > 0) {
                        html += `<table class="print-table"><thead><tr><th>Local de Atendimento</th><th>Quantidade</th><th>% do Total</th></tr></thead><tbody>`;
                        const total = Object.values(atendimentosPorLocal).reduce((a,b) => a+b, 0);
                        
                        Object.entries(atendimentosPorLocal)
                            .sort((a,b) => b[1] - a[1])
                            .forEach(([local, qtd]) => {
                                const percentual = ((qtd/total)*100).toFixed(1);
                                html += `<tr><td><strong>${local}</strong></td><td style="text-align: center;">${qtd}</td><td style="text-align: center;">${percentual}%</td></tr>`;
                            });
                        html += `</tbody></table>`;
                    } else {
                        html += `<p class="empty-state">Nenhum atendimento registrado neste período.</p>`;
                    }
                    break;
                    
                case 'pericias':
                    const pericias = [];
                    dados.pacientes.forEach(p => {
                        const viagensPaciente = viagensPeriodo.filter(v => v.pacientes.includes(p.id));
                        if (viagensPaciente.length > 0 && 
                            (p.procedimento.toLowerCase().includes('perícia') || 
                             p.procedimento.toLowerCase().includes('pericia'))) {
                            pericias.push({...p, viagens: viagensPaciente});
                        }
                    });
                    
                    html += `
                        <div class="stat-card" style="margin-bottom: 20px; max-width: 300px;">
                            <h3>Total de Perícias</h3>
                            <div class="number">${pericias.length}</div>
                        </div>
                    `;
                    
                    if (pericias.length > 0) {
                        html += `<table class="print-table"><thead><tr><th>Nome</th><th>Documento</th><th>Data</th><th>Procedimento</th><th>Status</th></tr></thead><tbody>`;
                        pericias.forEach(p => {
                            p.viagens.forEach(v => {
                                html += `
                                    <tr>
                                        <td><strong>${p.nome}</strong></td>
                                        <td>${p.documento}</td>
                                        <td>${new Date(v.data).toLocaleDateString('pt-BR')}</td>
                                        <td>${p.procedimento}</td>
                                        <td><span class="badge badge-success">Realizada</span></td>
                                    </tr>
                                `;
                            });
                        });
                        html += `</tbody></table>`;
                    } else {
                        html += `<p class="empty-state">Nenhuma perícia registrada neste período.</p>`;
                    }
                    break;
                    
                case 'motoristas':
                    const motoristasStats = {};
                    viagensPeriodo.forEach(v => {
                        const mot = dados.motoristas.find(m => m.id === v.motoristaId);
                        if (mot) {
                            if (!motoristasStats[mot.nome]) {
                                motoristasStats[mot.nome] = { viagens: 0, pacientes: 0, telefone: mot.telefone };
                            }
                            motoristasStats[mot.nome].viagens++;
                            motoristasStats[mot.nome].pacientes += v.pacientes.length;
                        }
                    });
                    
                    html += `<h4 style="margin-bottom: 15px;">Desempenho dos Motoristas</h4>`;
                    
                    if (Object.keys(motoristasStats).length > 0) {
                        html += `<table class="print-table"><thead><tr><th>Motorista</th><th>Telefone</th><th>Viagens</th><th>Pacientes Transportados</th><th>Média/Viagem</th></tr></thead><tbody>`;
                        
                        Object.entries(motoristasStats)
                            .sort((a,b) => b[1].viagens - a[1].viagens)
                            .forEach(([nome, stats]) => {
                                const media = (stats.pacientes / stats.viagens).toFixed(1);
                                html += `
                                    <tr>
                                        <td><strong>${nome}</strong></td>
                                        <td>${stats.telefone}</td>
                                        <td style="text-align: center;">${stats.viagens}</td>
                                        <td style="text-align: center;">${stats.pacientes}</td>
                                        <td style="text-align: center;">${media}</td>
                                    </tr>
                                `;
                            });
                        html += `</tbody></table>`;
                    } else {
                        html += `<p class="empty-state">Nenhuma viagem registrada neste período.</p>`;
                    }
                    break;
                    
                case 'veiculos':
                    const veiculosStats = {};
                    viagensPeriodo.forEach(v => {
                        const veic = dados.veiculos.find(ve => ve.id === v.veiculoId);
                        if (veic) {
                            if (!veiculosStats[veic.placa]) {
                                veiculosStats[veic.placa] = { 
                                    tipo: veic.tipo, 
                                    viagens: 0, 
                                    ocupacao: 0,
                                    capacidade: veic.capacidade 
                                };
                            }
                            veiculosStats[veic.placa].viagens++;
                            veiculosStats[veic.placa].ocupacao += v.ocupacao;
                        }
                    });
                    
                    html += `<h4 style="margin-bottom: 15px;">Utilização dos Veículos</h4>`;
                    
                    if (Object.keys(veiculosStats).length > 0) {
                        html += `<table class="print-table"><thead><tr><th>Placa</th><th>Tipo</th><th>Viagens</th><th>Passageiros</th><th>Média/Viagem</th><th>Utilização</th></tr></thead><tbody>`;
                        
                        Object.entries(veiculosStats).forEach(([placa, stats]) => {
                            const media = (stats.ocupacao / stats.viagens).toFixed(1);
                            const percentual = Math.min(100, (media / stats.capacidade) * 100).toFixed(0);
                            html += `
                                <tr>
                                    <td><strong>${placa}</strong></td>
                                    <td>${stats.tipo === 'carro' ? 'Carro' : stats.tipo === 'ambulancia' ? 'Ambulância' : 'Microônibus'}</td>
                                    <td style="text-align: center;">${stats.viagens}</td>
                                    <td style="text-align: center;">${stats.ocupacao}</td>
                                    <td style="text-align: center;">${media}</td>
                                    <td style="text-align: center;">
                                        <div class="lotacao-bar" style="height: 20px; width: 100px; display: inline-block;">
                                            <div class="lotacao-fill" style="width: ${percentual}%">${percentual}%</div>
                                        </div>
                                    </td>
                                </tr>
                            `;
                        });
                        html += `</tbody></table>`;
                    } else {
                        html += `<p class="empty-state">Nenhuma viagem registrada neste período.</p>`;
                    }
                    break;
            }
            
            html += `
                <div style="margin-top: 20px; text-align: right;">
                    <button class="btn btn-primary" onclick="window.print()">🖨️ Imprimir Relatório</button>
                </div>
                </div>
            `;
            
            container.innerHTML = html;
        }

        // ==================== ESTATÍSTICAS E UTILITÁRIOS ====================

        function updateStats() {
            document.getElementById('statPacientes').textContent = dados.pacientes.length;
            document.getElementById('statMotoristas').textContent = dados.motoristas.length;
            document.getElementById('statVeiculos').textContent = dados.veiculos.length;
            
            const hoje = new Date().toISOString().split('T')[0];
            document.getElementById('statViagens').textContent = dados.viagens.filter(v => v.data === hoje).length;
            
            // Atualizar próximas viagens no dashboard
            const tbody = document.querySelector('#tableProximasViagens tbody');
            if (tbody) {
                tbody.innerHTML = '';
                const proximasViagens = dados.viagens
                    .filter(v => v.data >= hoje)
                    .sort((a, b) => new Date(a.data) - new Date(b.data))
                    .slice(0, 5);
                
                if (proximasViagens.length === 0) {
                    document.getElementById('proximasViagensContainer').innerHTML = `
                        <div class="empty-state" style="padding: 20px;">
                            <p>Nenhuma viagem agendada para os próximos dias.</p>
                        </div>
                    `;
                } else {
                    // Recriar tabela se necessário
                    if (!document.querySelector('#tableProximasViagens')) {
                        document.getElementById('proximasViagensContainer').innerHTML = `
                            <table id="tableProximasViagens">
                                <thead>
                                    <tr>
                                        <th>Data</th>
                                        <th>Veículo</th>
                                        <th>Motorista</th>
                                        <th>Destino</th>
                                        <th>Pacientes</th>
                                        <th>Status</th>
                                    </tr>
                                </thead>
                                <tbody></tbody>
                            </table>
                        `;
                    }
                    
                    const tbodyNew = document.querySelector('#tableProximasViagens tbody');
                    proximasViagens.forEach(v => {
                        const veiculo = dados.veiculos.find(ve => ve.id === v.veiculoId);
                        const motorista = dados.motoristas.find(m => m.id === v.motoristaId);
                        const tr = document.createElement('tr');
                        tr.innerHTML = `
                            <td>${new Date(v.data).toLocaleDateString('pt-BR')}</td>
                            <td>${veiculo ? veiculo.placa : 'N/A'}</td>
                            <td>${motorista ? motorista.nome : 'N/A'}</td>
                            <td>${v.destino}</td>
                            <td>${v.ocupacao} pessoas</td>
                            <td><span class="badge badge-success">Agendada</span></td>
                        `;
                        tbodyNew.appendChild(tr);
                    });
                }
            }
        }

        function loadLogo(input, tipo) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const img = document.createElement('img');
                    img.src = e.target.result;
                    img.style.maxWidth = '100%';
                    img.style.maxHeight = '100%';
                    img.style.objectFit = 'contain';
                    
                    const placeholder = input.previousElementSibling;
                    placeholder.innerHTML = '';
                    placeholder.appendChild(img);
                    placeholder.style.border = 'none';
                    
                    // Salvar no localStorage
                    const logos = JSON.parse(localStorage.getItem(STORAGE_KEYS.logos) || '{}');
                    logos[tipo] = e.target.result;
                    localStorage.setItem(STORAGE_KEYS.logos, JSON.stringify(logos));
                    
                    showAlert(`✅ Logo ${tipo === 'pref' ? 'da Prefeitura' : 'da Secretaria de Saúde'} salvo!`);
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function carregarLogos() {
            const logos = JSON.parse(localStorage.getItem(STORAGE_KEYS.logos) || '{}');
            
            if (logos.prefeitura) {
                const placeholder = document.getElementById('textLogoPref').parentElement;
                placeholder.innerHTML = `<img src="${logos.prefeitura}" style="max-width: 100%; max-height: 100%; object-fit: contain;">`;
                placeholder.style.border = 'none';
            }
            
            if (logos.saude) {
                const placeholder = document.getElementById('textLogoSaude').parentElement;
                placeholder.innerHTML = `<img src="${logos.saude}" style="max-width: 100%; max-height: 100%; object-fit: contain;">`;
                placeholder.style.border = 'none';
            }
        }

        // Fechar modais ao clicar fora
        window.onclick = function(event) {
            if (event.target.classList.contains('modal')) {
                event.target.classList.remove('active');
            }
        }

        // Auto-salvamento a cada 30 segundos (backup extra)
        setInterval(() => {
            if (dados.pacientes.length > 0 || dados.motoristas.length > 0) {
                salvarDadosLocalStorage();
                console.log('💾 Auto-salvamento realizado');
            }
        }, 30000);

        // Salvar antes de fechar a página
        window.addEventListener('beforeunload', function() {
            salvarDadosLocalStorage();
        });
    </script>
</body>
</html>
