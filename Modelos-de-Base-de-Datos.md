# 🗄️ Modelos de Base de Datos

## 📋 Resumen
Modelos Django para PostgreSQL que forman el core del sistema SportPredict.

## 📊 Modelos Principales

```python
# models.py - Sistema de Predicciones Deportivas
from django.db import models
from django.contrib.auth.models import AbstractUser
from django.core.validators import MinValueValidator, MaxValueValidator


class Usuario(AbstractUser):
    """
    Usuario extendido con sistema de puntos y niveles
    """
    puntos_totales = models.IntegerField(default=0)
    nivel_experto = models.IntegerField(
        default=1,
        validators=[MinValueValidator(1), MaxValueValidator(100)]
    )
    fecha_registro = models.DateTimeField(auto_now_add=True)
    
    # Campos adicionales útiles
    avatar_url = models.URLField(blank=True, null=True)
    biografia = models.TextField(blank=True)
    pais = models.CharField(max_length=50, blank=True)
    
    # Estadísticas
    predicciones_totales = models.IntegerField(default=0)
    predicciones_acertadas = models.IntegerField(default=0)
    racha_actual = models.IntegerField(default=0)
    mejor_racha = models.IntegerField(default=0)
    
    class Meta:
        verbose_name = "Usuario"
        verbose_name_plural = "Usuarios"
        ordering = ['-puntos_totales', '-nivel_experto']
    
    def __str__(self):
        return f"{self.username} (Nivel {self.nivel_experto})"
    
    @property
    def porcentaje_aciertos(self):
        """Calcula el porcentaje de aciertos del usuario"""
        if self.predicciones_totales == 0:
            return 0
        return round((self.predicciones_acertadas / self.predicciones_totales) * 100, 2)


class Deporte(models.Model):
    """
    Categorías de deportes disponibles
    """
    nombre = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(max_length=50, unique=True)
    descripcion = models.TextField(blank=True)
    icono = models.CharField(max_length=50, blank=True, help_text="Nombre del icono (ej: ⚽)")
    activo = models.BooleanField(default=True)
    orden = models.IntegerField(default=0)
    
    class Meta:
        verbose_name = "Deporte"
        verbose_name_plural = "Deportes"
        ordering = ['orden', 'nombre']
    
    def __str__(self):
        return self.nombre


class Liga(models.Model):
    """
    Ligas/Competiciones dentro de cada deporte
    NUEVO: Útil para organizar mejor los equipos
    """
    nombre = models.CharField(max_length=100)
    deporte = models.ForeignKey(
        Deporte, 
        on_delete=models.CASCADE,
        related_name='ligas'
    )
    pais = models.CharField(max_length=50)
    nivel = models.IntegerField(
        default=1,
        help_text="1=Primera división, 2=Segunda, etc."
    )
    logo_url = models.URLField(blank=True)
    activa = models.BooleanField(default=True)
    
    class Meta:
        verbose_name = "Liga"
        verbose_name_plural = "Ligas"
        ordering = ['deporte', 'nivel', 'nombre']
        unique_together = ['nombre', 'deporte', 'pais']
    
    def __str__(self):
        return f"{self.nombre} ({self.pais})"


class Equipo(models.Model):
    """
    Equipos participantes
    """
    nombre = models.CharField(max_length=100)
    nombre_corto = models.CharField(max_length=20, blank=True)
    deporte = models.ForeignKey(
        Deporte, 
        on_delete=models.CASCADE,
        related_name='equipos'
    )
    liga = models.ForeignKey(
        Liga,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='equipos'
    )
    
    logo_url = models.URLField(blank=True)
    pais = models.CharField(max_length=50, blank=True)
    fundacion = models.IntegerField(null=True, blank=True)
    activo = models.BooleanField(default=True)
    
    # Estadísticas del equipo
    partidos_jugados = models.IntegerField(default=0)
    victorias = models.IntegerField(default=0)
    empates = models.IntegerField(default=0)
    derrotas = models.IntegerField(default=0)
    
    class Meta:
        verbose_name = "Equipo"
        verbose_name_plural = "Equipos"
        ordering = ['nombre']
        unique_together = ['nombre', 'deporte']
    
    def __str__(self):
        return f"{self.nombre} ({self.deporte.nombre})"


class Partido(models.Model):
    """
    Partidos/Eventos deportivos
    """
    ESTADOS_PARTIDO = [
        ('PROGRAMADO', 'Programado'),
        ('EN_VIVO', 'En Vivo'),
        ('FINALIZADO', 'Finalizado'),
        ('SUSPENDIDO', 'Suspendido'),
        ('CANCELADO', 'Cancelado'),
        ('POSPUESTO', 'Pospuesto'),
    ]
    
    # Equipos participantes
    equipo_local = models.ForeignKey(
        Equipo, 
        on_delete=models.CASCADE,
        related_name='partidos_local'
    )
    equipo_visitante = models.ForeignKey(
        Equipo, 
        on_delete=models.CASCADE,
        related_name='partidos_visitante'
    )
    
    # Información del partido
    liga = models.ForeignKey(
        Liga,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='partidos'
    )
    fecha_hora = models.DateTimeField(db_index=True)
    lugar = models.CharField(max_length=200, blank=True)
    jornada = models.IntegerField(null=True, blank=True)
    
    # Resultado
    resultado_local = models.IntegerField(null=True, blank=True)
    resultado_visitante = models.IntegerField(null=True, blank=True)
    estado = models.CharField(
        max_length=20, 
        choices=ESTADOS_PARTIDO,
        default='PROGRAMADO',
        db_index=True
    )
    
    # Estadísticas del partido
    total_predicciones = models.IntegerField(default=0)
    
    # Timestamps
    fecha_creacion = models.DateTimeField(auto_now_add=True)
    fecha_actualizacion = models.DateTimeField(auto_now=True)
    
    class Meta:
        verbose_name = "Partido"
        verbose_name_plural = "Partidos"
        ordering = ['-fecha_hora']
        indexes = [
            models.Index(fields=['fecha_hora', 'estado']),
            models.Index(fields=['equipo_local', 'equipo_visitante']),
        ]
    
    def __str__(self):
        return f"{self.equipo_local.nombre} vs {self.equipo_visitante.nombre}"
    
    @property
    def resultado_final(self):
        """Devuelve el resultado en formato legible"""
        if self.resultado_local is not None and self.resultado_visitante is not None:
            return f"{self.resultado_local}-{self.resultado_visitante}"
        return "Sin resultado"
    
    @property
    def puede_predecir(self):
        """Verifica si aún se puede hacer predicciones"""
        from django.utils import timezone
        return self.estado == 'PROGRAMADO' and self.fecha_hora > timezone.now()


class Prediccion(models.Model):
    """
    Predicciones realizadas por los usuarios
    """
    TIPOS_PREDICCION = [
        ('LOCAL', 'Victoria Local'),
        ('EMPATE', 'Empate'),
        ('VISITANTE', 'Victoria Visitante'),
    ]
    
    # Relaciones
    usuario = models.ForeignKey(
        Usuario, 
        on_delete=models.CASCADE,
        related_name='predicciones'
    )
    partido = models.ForeignKey(
        Partido, 
        on_delete=models.CASCADE,
        related_name='predicciones'
    )
    
    # Predicción del usuario
    tipo_prediccion = models.CharField(
        max_length=20,
        choices=TIPOS_PREDICCION
    )
    # Predicción específica (ej: "2-1", "3-0")
    resultado_predicho_local = models.IntegerField(null=True, blank=True)
    resultado_predicho_visitante = models.IntegerField(null=True, blank=True)
    
    # Resultado de la predicción
    es_correcta = models.BooleanField(null=True, blank=True)
    puntos_obtenidos = models.IntegerField(default=0)
    
    # Confianza del usuario (1-5 estrellas)
    nivel_confianza = models.IntegerField(
        default=3,
        validators=[MinValueValidator(1), MaxValueValidator(5)]
    )
    
    # Timestamps
    fecha_prediccion = models.DateTimeField(auto_now_add=True, db_index=True)
    fecha_evaluacion = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        verbose_name = "Predicción"
        verbose_name_plural = "Predicciones"
        ordering = ['-fecha_prediccion']
        unique_together = ['usuario', 'partido']  # Un usuario solo puede predecir una vez por partido
        indexes = [
            models.Index(fields=['usuario', 'es_correcta']),
            models.Index(fields=['partido', 'fecha_prediccion']),
        ]
    
    def __str__(self):
        return f"{self.usuario.username} predice {self.tipo_prediccion} en {self.partido}"
    
    @property
    def prediccion_detallada(self):
        """Devuelve la predicción en formato legible"""
        if self.resultado_predicho_local is not None and self.resultado_predicho_visitante is not None:
            return f"{self.resultado_predicho_local}-{self.resultado_predicho_visitante}"
        return self.tipo_prediccion


class Sistema_Puntos(models.Model):
    """
    Configuración del sistema de puntuación
    NUEVO: Para gestionar cómo se asignan puntos
    """
    nombre = models.CharField(max_length=100, unique=True)
    descripcion = models.TextField()
    
    # Puntuación por tipo de acierto
    puntos_resultado_exacto = models.IntegerField(default=5)
    puntos_ganador_correcto = models.IntegerField(default=3)
    puntos_diferencia_goles = models.IntegerField(default=1)
    
    # Multiplicadores
    multiplicador_confianza = models.BooleanField(
        default=True,
        help_text="¿Multiplicar puntos según nivel de confianza?"
    )
    multiplicador_racha = models.BooleanField(
        default=True,
        help_text="¿Bonus por rachas de aciertos?"
    )
    
    activo = models.BooleanField(default=True)
    
    class Meta:
        verbose_name = "Sistema de Puntos"
        verbose_name_plural = "Sistemas de Puntos"
    
    def __str__(self):
        return self.nombre


class Logro(models.Model):
    """
    Logros/Insignias que pueden desbloquear los usuarios
    NUEVO: Gamificación del sistema
    """
    nombre = models.CharField(max_length=100)
    descripcion = models.TextField()
    icono = models.CharField(max_length=50)
    
    # Condiciones para desbloquear
    condicion_tipo = models.CharField(
        max_length=50,
        choices=[
            ('PREDICCIONES', 'Total de predicciones'),
            ('RACHA', 'Racha de aciertos'),
            ('PORCENTAJE', 'Porcentaje de aciertos'),
            ('PUNTOS', 'Puntos totales'),
        ]
    )
    condicion_valor = models.IntegerField()
    
    # Recompensa
    puntos_bonus = models.IntegerField(default=0)
    
    activo = models.BooleanField(default=True)
    
    class Meta:
        verbose_name = "Logro"
        verbose_name_plural = "Logros"
    
    def __str__(self):
        return self.nombre


class LogroUsuario(models.Model):
    """
    Logros desbloqueados por cada usuario
    """
    usuario = models.ForeignKey(Usuario, on_delete=models.CASCADE)
    logro = models.ForeignKey(Logro, on_delete=models.CASCADE)
    fecha_obtencion = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        verbose_name = "Logro de Usuario"
        verbose_name_plural = "Logros de Usuarios"
        unique_together = ['usuario', 'logro']
        ordering = ['-fecha_obtencion']
    
    def __str__(self):
        return f"{self.usuario.username} desbloqueó {self.logro.nombre}"
```