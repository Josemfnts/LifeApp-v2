# Inicio 2027 y ejercicios en vídeo

Aparcado por Josema el 31/12/2026: «guárdalo para cuando retomemos LifeApp». No se ha construido nada.
Lo marcado como «propuesta» es de Claude y Josema no lo ha confirmado.

## 1. Inicio (reel https://www.instagram.com/reel/DhnJdeNhTfL/)

Siete ideas del reel y cómo encajan (propuesta):

| Idea | Estado en LifeApp | Qué hacer |
|---|---|---|
| Jerarquía, una sola nota del día | Hoy, tres cifras iguales en «Tu día» | Anillo grande con comida, entreno, hábitos y agenda |
| Cristal sobre un paisaje | Solo la barra inferior es de cristal | Foto de fondo y tarjetas translúcidas |
| Menú que sigue al ratón | En el móvil no hay ratón | Cápsula que se desliza al tocar |
| Gráficos que crecen | `src/components/finanzas/AnimatedNumber.tsx` | Reutilizarlo en Inicio |
| Objetos que responden | Agua en `nutriStore`; pasos y sueño en `HealthTab`/`health.ts` | Dibujar vaso, zapatilla y sol/luna |
| Tus metas | Objetivos a largo plazo, plegados abajo en Inicio | Subirlos |
| La cima | No está | El objetivo del año como ruta por una montaña |

- Mantener la paleta IMPULSO (negro y lima), no el morado del reel.
- Móvil primero: nota y cima arriba; agua, sueño y pasos en módulos pequeños, sin página larga.
- Cristal translúcido, sin refracción: comprobar en Safari de iPhone antes de contar con ella.
- Primer paso: maqueta móvil del Inicio para que Josema la apruebe antes de tocar la app.

## 2. Ejercicios en vídeo (reel https://www.instagram.com/reel/DhnSHa9Koj-/)

Lo que quiere Josema: que cada ejercicio lo haga una persona 3D realista, convirtiéndolos con la GPU,
y **sin pagar**.

MoveKit (https://movekit.com), comprobado el 31/12/2026:
- 850 ejercicios en MP4 (figura gris con el músculo en rojo). No son modelos 3D que se puedan girar.
- Datos (nombres en español, músculos, equipo): CC BY 4.0, citando a MoveKit.
- 14 clips limpios gratuitos:
  - Por la API sin clave (`https://api.movekit.com/v1/exercises?access=licensed`): hip thrust con barra,
    press militar sentado con mancuernas, jalón en máquina, sentadilla goblet, swing con kettlebell,
    aperturas en máquina, superman, talones a una pierna, rumano a una pierna, curl predicador con
    barra Z, press francés declinado, remo de pie en polea.
  - En https://movekit.com/downloads/movekit-free-sample.zip: dominadas y aperturas con mancuernas.
- Vistas previas de los 850 (480p, marca de agua): solo desarrollo y evaluación. Ni en la app
  publicada, ni sin la marca, ni convertidas con IA.
- La licencia de los clips deja editarlos con IA para la app propia; prohíbe entrenar modelos y
  publicar los archivos sueltos. **No subir los MP4 a este repo**: van en almacenamiento aparte.
- Precio si algún día se compra: 2,99 € por clip; pack completo 289 € (231 € en oferta hasta el 1/1/2027).

Plan (propuesta):
1. Versión de desarrollo, en rama y sin publicar, con las vistas previas enlazadas a los ejercicios de las rutinas.
2. Publicada: solo los clips limpios y los fabricados por nosotros.
3. Persona realista creada con IA, siempre la misma. Con los clips limpios, Wan2.2-Animate
   (Apache 2.0) cambia la figura; el resto se genera desde cero con postura inicial y final.
   Si la técnica sale mal, Josema se graba con el móvil y se pasa su movimiento.
4. Empezar por los 25 ejercicios más usados de los 187 nombres que hay en `src/data/rutinas_v*.json`.
5. Músculos trabajados en un cuerpo aparte junto al vídeo, porque el rojo se perdería en la conversión.

Sin probar: si el modelo reconoce la figura gris, si respeta barras y manos, y cuánta GPU gasta cada clip.
Prueba prevista, en Colab y con el visto bueno de Josema para gastar saldo: dominadas (convertir el clip
gratuito) y sentadilla con barra (desde cero).

Alternativa: pedir a MoveKit (hello@movekit.com) un permiso académico gratuito. No consta que lo ofrezcan.
