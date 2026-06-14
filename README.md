# act1-
se verificaron propiedades importantes como la linealidad, el desplazamiento temporal y el escalamiento en frecuencia, observando cómo afectan la representación espectral de las señales.
import numpy as np
import matplotlib.pyplot as plt

# Tiempo
fs = 1000
t = np.linspace(0, 1, fs)

# Señal senoidal
f = 10
senal = np.sin(2 * np.pi * f * t)

# Transformada de Fourier
fft_senal = np.fft.fft(senal)
frecuencias = np.fft.fftfreq(len(senal), 1/fs)

# Graficar señal
plt.figure(figsize=(10,4))
plt.plot(t, senal)
plt.title("Señal Senoidal")
plt.xlabel("Tiempo (s)")
plt.ylabel("Amplitud")
plt.grid()
plt.show()

# Graficar espectro
plt.figure(figsize=(10,4))
plt.plot(frecuencias, np.abs(fft_senal))
plt.title("Transformada de Fourier")
plt.xlabel("Frecuencia (Hz)")
plt.ylabel("Magnitud")
plt.grid()
plt.show()
