# contenidodigital
# Definición de Clase Base
class ContenidoDigital:
    def __init__(self, titulo, autor):
        self.titulo = titulo
        self.autor = autor
        # ENCAPSULAMIENTO:
        # El atributo __vistas es privado (indicado por el doble guion bajo).
        # No se puede acceder a él directamente desde fuera de la clase.
        self.__vistas = 0

    # Método Getter para acceder al atributo privado
    def obtener_vistas(self):
        return self.__vistas

    # Método Setter para modificar el atributo privado con validación logicá
    def agregar_vistas(self, cantidad):
        if cantidad > 0:
            self.__vistas += cantidad
            print(f"-> Se agregaron {cantidad} vistas a '{self.titulo}'.")
        else:
            print("Error: La cantidad de vistas debe ser positiva.")

    # Este método será sobrescrito por las clases hijas (Polimorfismo)
    def mostrar_info(self):
        print(f"\n[Archivo General] Título: {self.titulo} | Autor: {self.autor}")


# HERENCIA: Definición de Clase Derivada 1
class VideoLofi(ContenidoDigital):
    def __init__(self, titulo, autor, duracion):
        # Usamos super() para llamar al constructor de la clase padre
        super().__init__(titulo, autor)
        self.duracion = duracion  # Atributo específico de esta clase

    # POLIMORFISMO:
    # Sobrescritura del método mostrar_info para actuar diferente al de la clase padre
    def mostrar_info(self):
        vistas = self.obtener_vistas()  # Accedemos a través del getter
        print(f"\n📺 [VIDEO LOFI] '{self.titulo}'")
        print(f"   Duración: {self.duracion} min | Autor: {self.autor} | Vistas: {vistas}")


# HERENCIA: Definición de Clase Derivada 2
class Miniatura(ContenidoDigital):
    def __init__(self, titulo, autor, resolucion):
        super().__init__(titulo, autor)
        self.resolucion = resolucion

    # POLIMORFISMO:
    # Otra implementación diferente del mismo método
    def mostrar_info(self):
        print(f"\n🎨 [DISEÑO/MINIATURA] '{self.titulo}'")
        print(f"   Resolución: {self.resolucion} | Autor: {self.autor}")


# --- Bloque Principal de Ejecución ---
if __name__ == "__main__":
    # 1. Definición de Objetos (Instanciación)
    video_nuevo = VideoLofi("Study Beats & Rain", "Midnight Loop", "55:00")
    imagen_thumb = Miniatura("Cover Art - Chill Vibes", "Midnight Loop", "1920x1080")

    # 2. Demostración de Polimorfismo
    # Llamamos al mismo método, pero cada objeto responde de forma única
    video_nuevo.mostrar_info()
    imagen_thumb.mostrar_info()

    # 3. Demostración de Encapsulamiento
    # Intentar cambiar __vistas directamente daría error o no haría nada (dependiendo del IDE/contexto)
    # video_nuevo.__vistas = 500  <-- Esto no es la forma correcta

    # Usamos los métodos públicos para interactuar con datos privados
    video_nuevo.agregar_vistas(150)

    # Verificamos el cambio
    print(f"Vistas actuales del video: {video_nuevo.obtener_vistas()}")
