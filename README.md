# ACTIVIDAD FORMATIVA 2 - TRANSFORMADA DE FOURIER

import numpy as np
import matplotlib.pyplot as plt

print("="*60)
print("ANALISIS DE SEÑALES CON TRANSFORMADA DE FOURIER")
print("="*60)

# ============================================
# CREAR LÍNEA DE TIEMPO
# ============================================
print("\n🔹 Creando línea de tiempo...")

fs = 1000        # Puntos por segundo
duracion = 1     # 1 segundo
total_puntos = fs * duracion
tiempo = np.linspace(0, duracion, total_puntos)

print(f"   ✅ {total_puntos} puntos creados")

# ============================================
# CREAR SEÑALES
# ============================================
print("\n🔹 Creando señales...")

# Pulso rectangular
pulso = np.zeros(total_puntos)
pulso[400:600] = 1
print("   ✅ Pulso rectangular")

# Función escalón
escalon = np.zeros(total_puntos)
escalon[300:] = 1
print("   ✅ Función escalón")

# Señal senoidal
frecuencia = 5
senoidal = np.sin(2 * np.pi * frecuencia * tiempo)
print("   ✅ Señal senoidal (5 Hz)")

# ============================================
# FUNCIÓN PARA GRAFICAR
# ============================================
def graficar(titulo, senal, archivo):
    """Grafica señal en tiempo y frecuencia"""
    
    # Calcular Fourier
    fft_vals = np.fft.fft(senal)
    magnitud = np.abs(fft_vals)[:total_puntos//2] / total_puntos
    frecuencias = np.fft.fftfreq(total_puntos, 1/fs)[:total_puntos//2]
    
    # Crear figura
    plt.figure(figsize=(12, 5))
    
    # Tiempo
    plt.subplot(1, 2, 1)
    plt.plot(tiempo, senal, 'b-', linewidth=2)
    plt.title(f'{titulo} - Dominio del Tiempo')
    plt.xlabel('Tiempo (s)')
    plt.ylabel('Amplitud')
    plt.grid(True)
    plt.xlim(0, 1)
    
    # Frecuencia
    plt.subplot(1, 2, 2)
    plt.plot(frecuencias, magnitud, 'r-', linewidth=2)
    plt.title(f'{titulo} - Dominio de la Frecuencia')
    plt.xlabel('Frecuencia (Hz)')
    plt.ylabel('Magnitud')
    plt.grid(True)
    plt.xlim(0, 30)
    
    plt.tight_layout()
    plt.savefig(archivo)
    plt.show()
    print(f"   ✅ Gráfica guardada: {archivo}")

# ============================================
# GRAFICAR CADA SEÑAL
# ============================================
print("\n🔹 Generando gráficas...")

graficar("Pulso Rectangular", pulso, "01_pulso.png")
graficar("Función Escalón", escalon, "02_escalon.png")
graficar("Señal Senoidal", senoidal, "03_senoidal.png")

# ============================================
# VERIFICAR DESPLAZAMIENTO
# ============================================
print("\n🔹 Verificando desplazamiento...")

# Señal desplazada
desplazamiento = 0.2
puntos_desplaz = int(desplazamiento * fs)
senoidal_desplazada = np.roll(senoidal, puntos_desplaz)

# Calcular FFTs
fft_orig = np.abs(np.fft.fft(senoidal))[:total_puntos//2] / total_puntos
fft_desp = np.abs(np.fft.fft(senoidal_desplazada))[:total_puntos//2] / total_puntos
frecs = np.fft.fftfreq(total_puntos, 1/fs)[:total_puntos//2]

# Graficar comparación
plt.figure(figsize=(12, 8))

plt.subplot(2, 1, 1)
plt.plot(tiempo[:200], senoidal[:200], 'b-', label='Original')
plt.plot(tiempo[:200], senoidal_desplazada[:200], 'r--', label=f'Desplazada {desplazamiento}s')
plt.title('Comparación en el Tiempo')
plt.xlabel('Tiempo (s)')
plt.ylabel('Amplitud')
plt.legend()
plt.grid(True)

plt.subplot(2, 1, 2)
plt.plot(frecs[:100], fft_orig[:100], 'b-', label='Original')
plt.plot(frecs[:100], fft_desp[:100], 'r--', label='Desplazada')
plt.title('Comparación en Frecuencia (DEBEN SER IGUALES)')
plt.xlabel('Frecuencia (Hz)')
plt.ylabel('Magnitud')
plt.legend()
plt.grid(True)
plt.xlim(0, 30)

plt.tight_layout()
plt.savefig("04_comparacion.png")
plt.show()
print("   ✅ Gráfica guardada: 04_comparacion.png")

# ============================================
# RESUMEN FINAL
# ============================================
print("\n" + "="*60)
print("✅ PROGRAMA TERMINADO CORRECTAMENTE")
print("="*60)
print("\n📁 ARCHIVOS GENERADOS:")
print("   - 01_pulso.png")
print("   - 02_escalon.png")
print("   - 03_senoidal.png")
print("   - 04_comparacion.png")
print("\n" + "="*60)

