# Calculadora-de-rentabilidad-
Calculadora de rentabilidad para emprendedores 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Rentabilidad - Achiras Tradición</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #B8860B 0%, #DAA520 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            font-weight: bold;
        }
        
        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .content {
            padding: 40px;
        }
        
        .step {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 25px;
            margin-bottom: 20px;
            border-left: 5px solid #B8860B;
        }
        
        .step-number {
            background: #B8860B;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 15px;
        }
        
        .step h3 {
            color: #333;
            font-size: 1.3rem;
            margin-bottom: 15px;
        }
        
        .input-group {
            display: grid;
            grid-template-columns: 1fr 120px;
            gap: 10px;
            margin-bottom: 10px;
            align-items: center;
        }
        
        .input-group label {
            font-weight: 500;
            color: #555;
        }
        
        .input-group input {
            padding: 10px;
            border: 2px solid #e9ecef;
            border-radius: 5px;
            font-size: 1rem;
            text-align: right;
        }
        
        .input-group input:focus {
            outline: none;
            border-color: #B8860B;
        }
        
        .formula {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 8px;
            padding: 15px;
            margin: 15px 0;
            font-family: 'Courier New', monospace;
            font-weight: bold;
            color: #856404;
        }
        
        .warning {
            background: #f8d7da;
            border: 1px solid #f5c6cb;
            border-radius: 8px;
            padding: 15px;
            margin: 20px 0;
            color: #721c24;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .warning::before {
            content: "⚠️";
            font-size: 1.2rem;
        }
        
        .results {
            background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
            border-radius: 10px;
            padding: 25px;
            margin-top: 30px;
        }
        
        .result-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding: 10px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .result-label {
            font-weight: 600;
            color: #333;
        }
        
        .result-value {
            font-size: 1.2rem;
            font-weight: bold;
            color: #1976d2;
        }
        
        .margin-status {
            text-align: center;
            padding: 15px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 1.1rem;
            margin-top: 15px;
        }
        
        .good-margin {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .bad-margin {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        .btn-download {
            background: linear-gradient(135deg, #B8860B 0%, #DAA520 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            margin-top: 20px;
            transition: transform 0.2s;
        }
        
        .btn-download:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(184, 134, 11, 0.3);
        }
        
        .footer {
            background: #f8f9fa;
            padding: 20px;
            text-align: center;
            color: #666;
            border-top: 1px solid #e9ecef;
        }
        
        .footer strong {
            color: #B8860B;
        }
        
        @media (max-width: 768px) {
            .input-group {
                grid-template-columns: 1fr;
                gap: 5px;
            }
            
            .header h1 {
                font-size: 1.8rem;
            }
            
            .content {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎯 Calculadora de Rentabilidad</h1>
            <p>Descubre si tu producto realmente genera ganancia</p>
        </div>
        
        <div class="content">
            <div class="step">
                <div class="step-number">1</div>
                <h3>Calcula el costo real por unidad</h3>
                <div class="input-group">
                    <label>Materia prima por unidad:</label>
                    <input type="number" id="materiaPrima" placeholder="0" step="0.01">
                </div>
                <div class="input-group">
                    <label>Empaque por unidad:</label>
                    <input type="number" id="empaque" placeholder="0" step="0.01">
                </div>
                <div class="input-group">
                    <label>Mano de obra por unidad:</label>
                    <input type="number" id="manoObra" placeholder="0" step="0.01">
                </div>
                <div class="input-group">
                    <label>Servicios por unidad:</label>
                    <input type="number" id="servicios" placeholder="0" step="0.01">
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">2</div>
                <h3>Aplica fórmula de precio de venta</h3>
                <div class="input-group">
                    <label>Utilidad deseada (%):</label>
                    <input type="number" id="utilidad" placeholder="30" step="1">
                </div>
                <div class="input-group">
                    <label>Imprevistos (%):</label>
                    <input type="number" id="imprevistos" placeholder="10" step="1">
                </div>
                <div class="formula">
                    Precio = Costo × (1 + utilidad%) + % imprevistos
                </div>
            </div>
            
            <div class="step">
                <div class="step-number">3</div>
                <h3>Suma los costos ocultos</h3>
                <div class="input-group">
                    <label>Transporte por unidad:</label>
                    <input type="number" id="transporte" placeholder="0" step="0.01">
                </div>
                <div class="input-group">
                    <label>Pérdidas/mermas (%):</label>
                    <input type="number" id="perdidas" placeholder="5" step="0.1">
                </div>
                <div class="input-group">
                    <label>Promociones/descuentos (%):</label>
                    <input type="number" id="promociones" placeholder="0" step="0.1">
                </div>
                <div class="input-group">
                    <label>Gastos administrativos por unidad:</label>
                    <input type="number" id="gastosAdmin" placeholder="0" step="0.01">
                </div>
            </div>
            
            <div class="results">
                <h3 style="text-align: center; margin-bottom: 20px; color: #1976d2;">📊 Resultados de tu Producto</h3>
                
                <div class="result-item">
                    <span class="result-label">Costo Total por Unidad:</span>
                    <span class="result-value" id="costoTotal">$0</span>
                </div>
                
                <div class="result-item">
                    <span class="result-label">Precio de Venta Sugerido:</span>
                    <span class="result-value" id="precioVenta">$0</span>
                </div>
                
                <div class="result-item">
                    <span class="result-label">Ganancia por Unidad:</span>
                    <span class="result-value" id="ganancia">$0</span>
                </div>
                
                <div class="result-item">
                    <span class="result-label">Margen de Rentabilidad:</span>
                    <span class="result-value" id="margen">0%</span>
                </div>
                
                <div id="margenStatus" class="margin-status"></div>
            </div>
            
            <div class="warning">
                <div>
                    <strong>¡Importante!</strong> Si tu margen es menor al 30%, revisa tu estructura de costos. 
                    Puede que tengas costos ocultos o tu precio sea muy bajo.
                </div>
            </div>
            
            <button class="btn-download" onclick="descargarCalculadora()">
                📥 Descargar Calculadora en Excel
            </button>
        </div>
        
        <div class="footer">
            <p>Creado por <strong>Achiras Tradición</strong> - Ayudando a emprendedores a calcular su rentabilidad real</p>
            <p style="margin-top: 10px; font-size: 0.9rem;">💡 Sigue nuestros consejos empresariales en TikTok: @achirastradicion</p>
        </div>
    </div>

    <script>
        function calcular() {
            // Obtener valores
            const materiaPrima = parseFloat(document.getElementById('materiaPrima').value) || 0;
            const empaque = parseFloat(document.getElementById('empaque').value) || 0;
            const manoObra = parseFloat(document.getElementById('manoObra').value) || 0;
            const servicios = parseFloat(document.getElementById('servicios').value) || 0;
            const utilidad = parseFloat(document.getElementById('utilidad').value) || 30;
            const imprevistos = parseFloat(document.getElementById('imprevistos').value) || 10;
            const transporte = parseFloat(document.getElementById('transporte').value) || 0;
            const perdidas = parseFloat(document.getElementById('perdidas').value) || 5;
            const promociones = parseFloat(document.getElementById('promociones').value) || 0;
            const gastosAdmin = parseFloat(document.getElementById('gastosAdmin').value) || 0;
            
            // Cálculos
            const costoDirecto = materiaPrima + empaque + manoObra + servicios;
            const costoConPerdidas = costoDirecto * (1 + perdidas/100);
            const costoTotal = costoConPerdidas + transporte + gastosAdmin;
            
            const precioBase = costoTotal * (1 + utilidad/100);
            const precioConImprevistos = precioBase * (1 + imprevistos/100);
            const precioFinal = precioConImprevistos * (1 + promociones/100);
            
            const ganancia = precioFinal - costoTotal;
            const margen = ((ganancia / precioFinal) * 100);
            
            // Mostrar resultados
            document.getElementById('costoTotal').textContent = `$${costoTotal.toFixed(2)}`;
            document.getElementById('precioVenta').textContent = `$${precioFinal.toFixed(2)}`;
            document.getElementById('ganancia').textContent = `$${ganancia.toFixed(2)}`;
            document.getElementById('margen').textContent = `${margen.toFixed(1)}%`;
            
            // Estado del margen
            const margenStatus = document.getElementById('margenStatus');
            if (margen >= 30) {
                margenStatus.className = 'margin-status good-margin';
                margenStatus.textContent = `✅ ¡Excelente! Tu margen de ${margen.toFixed(1)}% es saludable`;
            } else if (margen >= 20) {
                margenStatus.className = 'margin-status';
                margenStatus.style.background = '#fff3cd';
                margenStatus.style.color = '#856404';
                margenStatus.style.border = '1px solid #ffeaa7';
                margenStatus.textContent = `⚠️ Margen aceptable (${margen.toFixed(1)}%), pero puedes mejorarlo`;
            } else {
                margenStatus.className = 'margin-status bad-margin';
                margenStatus.textContent = `❌ Margen bajo (${margen.toFixed(1)}%). ¡Revisa tus costos urgente!`;
            }
        }
        
        // Calcular automáticamente cuando cambien los valores
        document.querySelectorAll('input').forEach(input => {
            input.addEventListener('input', calcular);
        });
        
        // Cálculo inicial
        calcular();
        
        function descargarCalculadora() {
            // Simular descarga (en implementación real, generarías un archivo Excel)
            alert('¡Gracias por descargar! 📥\n\nEn la implementación real, aquí se descargaría un archivo Excel con la calculadora completa.\n\n✨ Sigue @achirastradicion en TikTok para más consejos empresariales');
            
            // Aquí iría la lógica real de descarga del Excel
            // Por ejemplo, usando librerías como SheetJS para generar el archivo
        }
    </script>
</body>
</html>
