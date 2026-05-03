# Configurações Marlin para Creality Sermoon V1 Pro

## Visão Geral

Este documento descreve as configurações do firmware Marlin para a impressora 3D **Creality Sermoon V1 Pro**.

## Especificações da Impressora

| Parâmetro | Valor |
|-----------|-------|
| Área de Impressão | 175 x 175 x 175 mm |
| Tipo de Extrusora | Direct Drive (extrusora única) |
| Diâmetro do Filamento | 1.75 mm |
| Hotend | All-metal (até 260°C) |
| Mesa Aquecida | Sim (até 100°C) |
| Nivelamento | Manual (4 parafusos) |
| Display | LCD básico com botão rotativo |
| Endstops | Mecânicos (X, Y, Z) |
| Sensor de Filamento | Opcional (runout sensor) |

## Arquivos de Configuração Criados

### 1. Board Definition (PlatformIO)
**Arquivo:** `buildroot/share/PlatformIO/boards/marlin_CREALITY_SERMOON_V1_PRO.json`

Definição da placa para o PlatformIO com:
- MCU: STM32F401RET6 (Cortex-M4)
- Flash: 512KB
- RAM: 64KB
- Frequência: 84MHz

### 2. Environment Build (platformio.ini)
**Arquivo:** `ini/stm32f4.ini`

Ambientes de build adicionados:
- `STM32F401RE_sermoon_v1_pro` - Build padrão com bootloader
- `STM32F401RE_sermoon_v1_pro_jlink` - Upload via J-Link
- `STM32F401RE_sermoon_v1_pro_stlink` - Upload via ST-Link

### 3. Configuration.h Modificado
**Arquivo:** `Marlin/Configuration.h`

Principais alterações:

#### Informações Básicas
```cpp
#define STRING_CONFIG_H_AUTHOR "(Creality Sermoon V1 Pro)"
#define MOTHERBOARD BOARD_CREALITY_SERMOON_V1_PRO
```

#### Dimensões da Área de Impressão
```cpp
#define X_BED_SIZE 175
#define Y_BED_SIZE 175
#define Z_MAX_POS 175
```

#### Steps por Unidade (padrão)
```cpp
#define DEFAULT_AXIS_STEPS_PER_UNIT { 80, 80, 400, 93 }
// X/Y: 80 steps/mm (motor 1.8° + 16x microstep + correia GT2)
// Z: 400 steps/mm (motor 1.8° + 16x microstep + fuso T8x2)
// E: 93 steps/mm (extrusora direct drive - AJUSTAR!)
```

#### Velocidades Máximas
```cpp
#define DEFAULT_MAX_FEEDRATE { 300, 300, 10, 50 }
// X/Y: 300 mm/s
// Z: 10 mm/s
// E: 50 mm/s
```

#### Acelerações Máximas
```cpp
#define DEFAULT_MAX_ACCELERATION { 3000, 3000, 100, 5000 }
// X/Y: 3000 mm/s²
// Z: 100 mm/s²
// E: 5000 mm/s²
```

#### Temperaturas
```cpp
#define HEATER_0_MAXTEMP 275  // Hotend all-metal
#define BED_MAXTEMP 120       // Mesa aquecida
#define TEMP_SENSOR_0 1       // Termistor 100k (padrão EPCOS)
#define TEMP_SENSOR_BED 1     // Termistor 100k (padrão EPCOS)
```

## Como Compilar

### Pré-requisitos
1. PlatformIO instalado (via VSCode ou CLI)
2. Marlin Firmware 2.1.x

### Passos para Compilação

1. **Clone o repositório Marlin** (se ainda não tiver):
   ```bash
   git clone https://github.com/MarlinFirmware/Marlin.git
   cd Marlin
   ```

2. **Copie os arquivos de configuração**:
   - Copie `marlin_CREALITY_SERMOON_V1_PRO.json` para `buildroot/share/PlatformIO/boards/`
   - Adicione as seções ao `ini/stm32f4.ini`
   - Substitua `Configuration.h` pelo configurado

3. **Compile**:
   ```bash
   # Build padrão (com bootloader)
   pio run -e STM32F401RE_sermoon_v1_pro
   
   # Ou com upload via ST-Link
   pio run -e STM32F401RE_sermoon_v1_pro_stlink --target upload
   ```

4. **O firmware compilado** estará em:
   ```
   .pio/build/STM32F401RE_sermoon_v1_pro/firmware.bin
   ```

## Calibração Inicial

### 1. Steps por Milímetro (M92)
Os valores padrão são apenas estimativas. Calibre cada eixo:

```gcode
; Medir distância real percorrida
G1 X100 F3000
; Se não percorreu exatamente 100mm, ajuste:
M92 X[novo_valor]
; Salvar
M500
```

**Valores típicos para calibração:**
- **X/Y**: Comece com 80 e ajuste conforme medição
- **Z**: Comece com 400 (fuso T8x2 = 2mm volta, 1.8° = 200 passos, 16x microstep)
- **E**: **CRÍTICO** - Varia conforme extrusora. Use método de extrusão:
  ```gcode
  M92 E93
  G1 E100 F100  ; Extrude 100mm
  ; Meça quanto foi extrudado realmente
  ; Novo valor = (100 / medido) * valor_atual
  ```

### 2. PID Tuning

**Hotend:**
```gcode
M303 E0 S200 C8
; Aplique os valores com M301 P[kp] I[ki] D[kd]
M500
```

**Mesa Aquecida:**
```gcode
M303 E-1 S60 C8
; Aplique os valores com M304 P[kp] I[ki] D[kd]
M500
```

### 3. Fim de Curso (Endstops)
Verifique a lógica dos endstops:
```gcode
M119  ; Reporta estado dos endstops
```

Se estiverem invertidos, ajuste em `Configuration.h`:
```cpp
#define X_MIN_ENDSTOP_HIT_STATE LOW  // ou HIGH
#define Y_MIN_ENDSTOP_HIT_STATE LOW
#define Z_MIN_ENDSTOP_HIT_STATE LOW
```

### 4. Direção dos Motores
Se algum motor girar na direção errada, inverta no `Configuration_adv.h`:
```cpp
#define INVERT_X_DIR false
#define INVERT_Y_DIR true
#define INVERT_Z_DIR false
#define INVERT_E0_DIR false  // Ajuste conforme extrusora
```

## Sensor de Filamento (Opcional)

Se sua Sermoon V1 Pro tiver sensor de filamento:

```cpp
#define FILAMENT_RUNOUT_SENSOR
#if ENABLED(FILAMENT_RUNOUT_SENSOR)
  #define FIL_RUNOUT_ENABLED_DEFAULT true
  #define NUM_RUNOUT_SENSORS 1
  #define FIL_RUNOUT_STATE LOW
  #define FIL_RUNOUT_PULLUP
  #define FILAMENT_RUNOUT_SCRIPT "M600"
#endif
```

## Problemas Comuns

### Firmware não inicia
- Verifique se o offset do bootloader está correto (0x10000)
- Tente rebuild limpo: `pio run -t clean`

### Temperatura incorreta
- Verifique o tipo de termistor (`TEMP_SENSOR_0`)
- Sermoon usa termistor 100k padrão (valor 1)

### Extrusão inconsistente
- **Calibre E-steps!** Este é o problema mais comum
- Verifique se a extrusora não está patinando
- Ajuste temperatura conforme filamento

### Vibração excessiva
- Reduza aceleração: `M201 X2000 Y2000`
- Ative S-Curve acceleration em `Configuration.h`:
  ```cpp
  #define S_CURVE_ACCELERATION
  ```

## Notas Importantes

⚠️ **ATENÇÃO:** 
1. Sempre faça backup do firmware original antes de flashear
2. Teste primeiro sem a mesa aquecida para verificar temperaturas
3. Calibre E-steps antes de qualquer impressão
4. Monitore a primeira impressão completa

## Recursos Adicionais

- **Guia Oficial Marlin**: https://marlinfw.org/docs/configuration/configuration.html
- **Calculadora de Steps**: https://blog.prusa3d.com/calculator_3416/
- **Guia de Calibração**: https://teachingtechyt.github.io/calibration.html

## Suporte

Para issues específicos da Sermoon V1 Pro:
- Fórum Creality: https://forum.creality.com/
- Grupo Facebook: Creality Sermoon Users
- Reddit: r/CrealitySermoon

---

**Versão do Documento:** 1.0  
**Data:** 2024  
**Firmware Base:** Marlin 2.1.x
