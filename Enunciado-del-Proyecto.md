Wiki HospitalDeLosAndes---Backend.

# Enunciado Del Proyecto

El hospital Cardiológico de Santa Fe es una institución privada en Bogotá con más de 30 años de experiencia en el diagnóstico, cuidado y manejo de enfermedades cardiacas. El hospital es muy eficiente en el área de emergencias y cirugías, su equipo ha tratado cientos de casos complejos y es referente a nivel nacional en el área de cardiología. 

### PROBLEMA

Con toda su experiencia, las directivas desean mejorar su división de prevención, rehabilitación y cuidados externos. Actualmente, el hospital sólo dispone de 500 camas para pacientes en diversos grados de salud y atiende alrededor de 1000 pacientes al mes, los cuales pueden estar internados o seguir algún tratamiento posoperatorio o de cuidados ambulatorios desde sus hogares. 

### DESCRIPCIÓN DEL SISTEMA A CONSTRUIR

Los pacientes en postoperatorio o rehabilitación deben ir al hospital una vez por semana para realizarse un conjunto de exámenes de acuerdo a su cardiopatía y así saber el estado de salud actual y ajustar el tratamiento de ser necesario. 

El hospital ve este proceso como algo dispendioso y complicado ya que cerca del 50 % de sus pacientes tiene que cambiar el horario de sus exámenes durante la semana y casi un 80 % de ellos cancela una cita por lo menos una vez al mes. La inasistencia afecta el plan de rehabilitación de los pacientes y los pone en riesgo de recaídas de salud o nuevas condiciones producto de la desatención.

El hospital, se ha aliado con Thing Worx S.A.S. para darle a sus pacientes en rehabilitación unos brazaletes inteligentes que recopilan información cardiaca relevante para las diferentes cardiopatías (i.e., frecuencia cardiaca, presión sanguínea, nivel de estrés). Desde un punto de vista operacional los componentes del sistema interactúan como sigue:

1. El dispositivo le recuerda al paciente que debe medir la información cardíaca. 

2. Una vez hecha la medición, el brazalete se sincroniza con un dispositivo móvil del paciente con el fin de:

      * Mostrar al paciente dicha información y un dictamen que se encuentra en cualquiera de 3 niveles: rojo    (requiere atención médica de urgencia ya que es un paciente de alto riesgo, i.e., recientemente infartado o con cirugía mayor), amarillo (debe darse un consejo relacionado a la higiene de vida, e.g., relajarse y alejarse de una situación de estrés cuando se detecte un ascenso en la tensión ) y verde (todo está bien, siga con su higiene de vida). De igual manera, debe ser posible ver la información cardíaca reportada en un período de tiempo a través de gráficas simples en el dispositivo.

      * Reportar al hospital la información cardíaca del paciente periódicamente.

      * Cuando la condición de salud se encuentra en nivel rojo, el dispositivo debe  notificar a la ambulancia, los servicios de emergencia del hospital y al médico tratante de la ubicación (GPS) y condición actual del paciente para coordinar la atención y tomar el menor de tiempo posible para llegar a donde el paciente y atenderlo. La emergencia debe quedar guardada en el sistema.

3. A partir de la información cardíaca reportada, los médicos pueden enviar a los dispositivos consejos de cuidado relacionados a dieta, actividad física, toma de medicamentos, asistencia a citas médicas. Sólo los médicos especialistas autorizados pueden reconfigurar los parámetros de los marcapasos para regular el ritmo cardíaco de un paciente, primero se reporta al dispositivo inteligente y luego de éste al marcapasos.

4. Cada paciente puede tener uno o más de un médico asignado en cualquier momento de su tratamiento y que cada una de las decisiones, sea tratamientos, exámenes o diagnósticos deben estar completamente documentados dentro de la historia clínica digital, la cual se utiliza como sustento para el pago y notificación de procedimientos con las EPS. 
 
[Ir a indice](SAD)