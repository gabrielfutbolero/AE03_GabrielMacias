# AE03_GabrielMacias

# &#128170; Diario de Entrenamiento: Proyecto Fénix 2.0

*Este cuaderno documenta el plan de entrenamiento y nutrición de la fase "Fénix 2.0" del usuario **@IronWill**.\
Objetivo: **Hipertrofia Funcional.***

### &#128211; Índice
+ Introducción: Meta y Filosofía
+ Rutina de la Semana 1: **"El Despertar"**
+ Registro de Nutrición
+ Análisis y Conclusiones

  ---

 ### Introducción: Meta y Filosofía [[Ir al Índice]](#índice)

El proyecto **Fénix 2.0*** busca una transformación completa. No solo se trata de **levantar más** &#127947;, sino de mejorar la movilidad y la resistencia.

**Aquí tienes una vista del gimnasio antes de que empiece el ajetreo:**
![](https://www.dir.cat/blog/wp-content/uploads/2019/06/montar-abrir-un-gimnasio-bdir-lesseps.jpg)

<div class="alert alert-warning" role="alert">
<b>Advertencia:</b> Cualquier dolor agudo debe detener la sesión inmediatamente. La seguridad es la <b>prioridad</b> número uno &#129351;.
</div>

<div class="alert alert-info" role="alert">
<b>Información:</b> La fase actual dura 8 semanas. Los resultados iniciales se publicarán en el [blog del gimnasio][blog-gimnasio].
</div>

---

### Rutina de la Semana 1: "El Despertar" [[Ir al Índice]](#índice)

La primera semana se centra en la adaptación muscular y la **activación del core**.

&#128198;**Día 1:Pierna y Empuje (Lunes)**

El foco está en el volumen bajo a moderado, priorizando la **forma** sobre el peso.
El RPE (Razón de Esfuerzo Percibido) debe mantenerse en 7/10.

**Aquí una imagen ilustrativa de una sentadilla correcta:**
![](https://www.sportlife.es/uploads/s1/76/32/81/9/article-sentadilla-cero-cien-seis-pasos-58e3b95de0f90.jpeg)

&#128221; **Ejercicios Clave**

+ **Sentadillas:** 4 series de 8 repeticiones. (Mantener la rodilla  alineada con el pie)
+ **Press de Banca** (agarre cerrado): 3 series de 10-12 repeticiones.
+ **Prensa de Piernas:** 3 series de 15 repeticiones (activación).

&#129332; **Progresión de Calentamiento**
El calentamiento es crucial para prevenir lesiones, especialmente en ejercicios compuestos &#129461;.

1. **Activación General**

   + Cintra/Elíptica: 5 minutos.
     
   + Rotaciones Articulares.
     
3. **Activación Específica**
   * *Mini-banda* (glúteos).
   * Movilidad de hombros
   * Elevación de talones (Calf **Biceps** activación).

---

&#128187; **Bloque de Código para Cálculo de 1RM Estimado**

Utilizaremos la fórmula de Epley para estimar el Máximo de Una Repetición (1RM) basado en un levantamiento de 5 repeticiones: 1RM = Peso x (1 + (Reps/30)).

``` python
# Función para estimar el 1RM
def calcular_1rm(peso, reps):
    """
    Calcula el 1RM estimado usando la fórmula de Epley.
    Peso en kg, Reps como entero.
    """
    if reps <= 0 or reps > 12:
        return "Error: Repeticiones fuera de rango (1-12)."
    
    # Redondeado a dos decimales para el reporte
    rm_estimado = peso * (1 + reps / 30)
    return round(rm_estimado, 2)

# Ejemplo: 100 kg levantados 5 veces en Press Banca
peso_ejemplo = 100
reps_ejemplo = 5

rm_calculado = calcular_1rm(peso_ejemplo, reps_ejemplo)

print(f"Peso: {peso_ejemplo} kg, Reps: {reps_ejemplo}")
print(f"1RM estimado: {rm_calculado} kg.")
```

---

### Registro de Nutrición [[Ir al Índice]](#índice)

El plan nutricional se basa en una ingesta de 3 comidas principales y **2 snacks.** La vieja creencia de que hay que ~~comer carbohidratos solo antes de las 6 p.m.~~ está **desactualizada**; lo importante es el total diario.

&#127822; **Macros Diarios (Objetivo: 2800kcal)**

| Macronutriente | Objetivo | Fuentes Principales | 
| -------: |:----------:|:--------| 
| Proteínas | **180** | Pollo, Lentejas, Suplementos |
| Carbohidratos | 350 | Avena, Arroz, Papa Dulce |
| Grasas | 78 | Aguacate, Nueces, Aceite de Oliva |

<!-- El usuario debe asegurarse de hidratarse correctamente. ¡Mínimo 3 litros de H2O -->

&#128167; **Hidratación y Suplementos**

El Dr. K. Sterling, en su libro *"La Bioquímica del Atleta" [ReferenciaBioquimica], subraya la importancia de los electrolitos.

+ **BCAA's** (Aminoácidos de Cadena Ramificada)
+ **Creatina**: 5gr al día.
+ **Vitamina D**: 5000 IU.

---

### Análisis y Conclusiones [[Ir al Índice]](#índice)

La primera semana fue un éxito &#129395;. Los niveles de energía se mantuvieron altos. La única dificultad fue la fatiga en el músculo **trapecio superior** (ver [web de estiramientos correctos](https://www.google.com/search?q=https://www.ejemplo-estiramiento.com "Muchisimos estiramientos"). ).

**Aquí tienes una imagen de motivación de un deportista terminando un entrenamiento:**
![](https://media.gettyimages.com/id/600397380/es/foto/sin-esfuerzo-no-hay-recompensa.jpg?s=612x612&w=gi&k=20&c=XvCxoamLf_lUMUSJj6HuNracBFWcVUnO2A2A9KmImx4=)

*Próximos pasos:*

1. **Aumentar** el peso en ejercicios de **Empuje** (Lunes).
2. **Disminuir** la ingesta de carbohidratos en la noche.
3. **Monitorear** el sueño &#128564; (mínimo 7 horas).

---

$^1$ **Aethelred:** Referencia al **coach** que diseñó el plan inicial, famoso por su método de **entrenamiento funcional** Aethelred.


[ReferenciaBioquimica]: https://es.wikipedia.org/wiki/Bioqu%C3%ADmica
[blog-gimnasio]: https://www.vivagym.com/es-es/blog/
