Excelente. Eso es exactamente lo que necesita la Sección 5.4. Tienes:

1. **Red de dispersión** — el procedimiento interno del dispersor (red de paso)
2. **Red de dilución** — el procedimiento interno del diluidor (red de paso)
3. **Red de evolución conjunta** — la red de etapa que compone ambas (integración DIS-DIL)
4. **Tabla de interacción** — define cómo se comunican las redes (transferencia de producto entre etapas)

Esto es perfecto para explicar la **composición por refinamiento** y la **interacción entre holones recurso**. Vamos a estructurarlo.

---

## 📚 Desarrollo de la Sección 5.4.3 con tus redes

```latex
\subsection{Ejemplo Gráfico: Composición de la Ruta DIS-DIL}
\label{sec:planificacion:composicion:ejemplo}

Para ilustrar el mecanismo de composición por refinamiento, utilizaremos las redes desarrolladas para el caso de Pinturas Alcor durante el proceso de formalización descrito en el Capítulo 4. El proceso de fabricación de una pintura base agua que sigue la ruta DIS-DIL requiere la ejecución secuencial de dos servicios: dispersión y dilución. Cada uno de estos servicios es ofrecido por distintos holones recurso: dispersores (como \texttt{DIS-A}) y diluidores (como \texttt{DIL-1}).

\subsubsection{Las Redes de Paso: Procedimientos Internos de los Recursos}

El procedimiento interno de un dispersor se formalizó en la \textbf{Red de Dispersión} (Figura~\ref{fig:red_dispersion}), que consta de 16 lugares y 18 transiciones. Esta red captura el conocimiento operacional del operador del dispersor:

\begin{itemize}
	\item \textbf{Lavado del equipo} (\texttt{Lavando}): preparación del equipo entre lotes. Duración: 15 minutos.
	\item \textbf{Carga de agua y aditivos} (\texttt{Cargando l\'{\i}quidos}): adición de la fase líquida. Duración: 10 minutos.
	\item \textbf{Carga de pigmentos} (\texttt{Agregando s\'olidos}): incorporación de los sólidos. Duración: 12 minutos.
	\item \textbf{Dispersión de alta velocidad} (\texttt{Dispersando}): etapa principal de disgregación de partículas. Duración: 45 minutos.
	\item \textbf{Verificación de finura} (\texttt{Chequeando disp}): control de calidad intermedio. Duración: 8 minutos.
	\item \textbf{Rama de ajuste} (\texttt{Ajustando}): si la finura no es la adecuada, se realiza un ajuste (15 minutos) y se repite la dispersión.
	\item \textbf{Descarga} (\texttt{Descargando}): transferencia del producto al siguiente recurso. Duración: 10 minutos.
\end{itemize}

\begin{figure}[ht]
	\centering
	\includegraphics[width=0.85\linewidth]{figuras/red_dispersion}
	\caption{Red de paso del dispersor (\texttt{DIS-A}) en WoPeD. Los lugares de procesamiento se muestran en gris; los lugares de espera en blanco. La estructura de decisión después de \texttt{Chequeando disp} implementa la rama de rework.}
	\label{fig:red_dispersion}
\end{figure}

De manera análoga, el procedimiento interno del diluidor se formalizó en la \textbf{Red de Dilución} (Figura~\ref{fig:red_dilucion}), que consta de 12 lugares y 14 transiciones. Esta red captura:

\begin{itemize}
	\item \textbf{Recepción de base dispersada} (\texttt{Recibiendo base}): transferencia desde el dispersor. Duración: 5 minutos.
	\item \textbf{Carga de resina y aditivos} (\texttt{Cargando resina}): adición de los componentes de acabado. Duración: 10 minutos.
	\item \textbf{Mezcla y homogenización} (\texttt{Diluyendo}): integración de todos los componentes. Duración: 25 minutos.
	\item \textbf{Verificación de laboratorio} (\texttt{Chequeando lab}): control de calidad final. Duración: 10 minutos.
	\item \textbf{Descarte} (\texttt{Descarte}): rama para lotes fuera de especificación (no se utiliza en el flujo normal).
\end{itemize}

\begin{figure}[ht]
	\centering
	\includegraphics[width=0.85\linewidth]{figuras/red_dilucion}
	\caption{Red de paso del diluidor (\texttt{DIL-1}) en WoPeD. La etapa de dilución incluye la mezcla final y la verificación de laboratorio.}
	\label{fig:red_dilucion}
\end{figure}

\subsubsection{La Red de Evolución Conjunta: Integración de Etapas}

La \textbf{Red de Evolución Conjunta} (Figura~\ref{fig:red_evolucion_conjunta}) es la red de etapa que describe el flujo macro del producto a través de la planta. Para la ruta DIS-DIL, esta red contiene los lugares que representan los estados del lote en el sistema y las transiciones que representan las etapas de transformación.

\begin{figure}[ht]
	\centering
	\includegraphics[width=0.85\linewidth]{figuras/DIS-DILIntegracion}
	\caption{Red de evolución conjunta para la ruta DIS-DIL en Pinturas Alcor. Las transiciones \texttt{Dispersando} y \texttt{Diluyendo} representan las etapas que serán refinadas por las redes de paso de los recursos.}
	\label{fig:red_evolucion_conjunta}
\end{figure}

La red contiene los siguientes elementos relevantes:

\begin{itemize}
	\item \texttt{Reposo} ($p_1$): marcado inicial, representa que el sistema está listo para iniciar un nuevo lote.
	\item \texttt{Esperando inicio dispersión} ($p_2$): lugar de espera donde el lote aguarda antes de comenzar la dispersión.
	\item \textbf{\texttt{Dispersando}} ($t_1$): transición que representa la etapa de dispersión. Será refinada por la red de paso del dispersor asignado.
	\item \texttt{Esperando por dilución} ($p_3$): lugar de espera entre dispersión y dilución.
	\item \textbf{\texttt{Diluyendo}} ($t_2$): transición que representa la etapa de dilución. Será refinada por la red de paso del diluidor asignado.
	\item \texttt{Esperando por envasado} ($p_{23}$): lugar de espera antes del envasado.
	\item \texttt{Envasando} ($t_3$): transición de envasado (no refinada en este ejemplo).
\end{itemize}

\subsubsection{La Interacción entre Redes: Transferencia de Producto}

La conexión entre la red de dispersión y la red de dilución no es automática: requiere que el producto pase físicamente de un equipo al otro. Esta transferencia está modelada en la tabla de interacción que define cómo se comunican las redes. La Tabla~\ref{tab:interaccion_redes} muestra los puntos de interacción entre las redes de paso de los recursos y la red de evolución conjunta.

\begin{table}[ht]
	\centering
	\caption{Tabla de interacción entre redes para la ruta DIS-DIL.}
	\label{tab:interaccion_redes}
	\small
	\begin{tabular}{llll}
		\toprule
		\textbf{Red origen} & \textbf{Lugar/Transición origen} & \textbf{Red destino} & \textbf{Lugar/Transición destino} \\
		\midrule
		Red de dispersión & \texttt{Descargando} (transición final) & Red evolución & \texttt{Esperando por dilución} \\
		Red evolución & \texttt{Esperando por dilución} & Red de dilución & \texttt{Recibiendo base} (transición inicial) \\
		Red de dilución & \texttt{Descarga final} (transición final) & Red evolución & \texttt{Esperando por envasado} \\
		\bottomrule
	\end{tabular}
\end{table}

Esta tabla establece que:

\begin{enumerate}
	\item Al finalizar la red de dispersión (cuando se dispara la transición \texttt{Descargando}), el token se deposita en el lugar \texttt{Esperando por dilución} de la red de evolución.
	\item Desde \texttt{Esperando por dilución}, el token puede activar la red de dilución, entrando por su transición inicial \texttt{Recibiendo base}.
	\item Al finalizar la red de dilución (transición \texttt{Descarga final}), el token se deposita en \texttt{Esperando por envasado} para continuar con la siguiente etapa.
\end{enumerate}

Esta estructura de interacción es la que permite que las redes de paso se encadenen correctamente al ser refinadas. El mecanismo de refinamiento, combinado con las reglas de interacción, produce la red compuesta completa para una asignación específica de recursos.

\subsubsection{La Red Compuesta Resultante}

Cuando el planificador asigna el dispersor \texttt{DIS-A} y el diluidor \texttt{DIL-1} a las etapas correspondientes, el refinamiento de las transiciones \texttt{Dispersando} y \texttt{Diluyendo} produce la red compuesta de la Figura~\ref{fig:red_compuesta_dis_dil}.

\begin{figure}[ht]
	\centering
	\includegraphics[width=0.9\linewidth]{figuras/red_compuesta_dis_dil}
	\caption{Red compuesta resultante del refinamiento de ambas etapas. La transición \texttt{Dispersando} ha sido reemplazada por la red de dispersión; la transición \texttt{Diluyendo} ha sido reemplazada por la red de dilución. Los lugares de interacción (\texttt{Esperando por dilución}) conectan ambas subredes según la tabla de interacción.}
	\label{fig:red_compuesta_dis_dil}
\end{figure}

En esta red compuesta, el token que representa el lote de producción:
\begin{enumerate}
	\item Entra por \texttt{Esperando inicio dispersión}.
	\item Recorre toda la red de dispersión (lavado, cargas, dispersión, verificación, posible ajuste, descarga).
	\item Emerge en \texttt{Esperando por dilución}.
	\item Recorre toda la red de dilución (recepción, carga de resina, mezcla, verificación, descarga).
	\item Finaliza en \texttt{Esperando por envasado}.
\end{enumerate}

El coste acumulado a lo largo de este recorrido es la suma de los costes de todas las actividades en ambas subredes, con la corrección por rendimiento que se aplica en cada etapa (la pérdida de material durante la dispersión afecta la cantidad que llega a la dilución).

\subsubsection{Composición para Diferentes Asignaciones}

La misma red de evolución conjunta se utiliza para todas las combinaciones de recursos. Lo que cambia es qué red de paso se inserta en cada refinamiento. Por ejemplo:

\begin{itemize}
	\item Si se asigna \texttt{DIS-A} y \texttt{DIL-1}, se refina \texttt{Dispersando} con la red de dispersión de \texttt{DIS-A} y \texttt{Diluyendo} con la red de dilución de \texttt{DIL-1}.
	\item Si se asigna \texttt{DIS-B} y \texttt{DIL-2}, se refinan con las redes correspondientes a esos recursos.
	\item Si la red de evolución tuviera más etapas (como DIS-MOL-DIL), se refinarían más transiciones.
\end{itemize}

Este diseño permite que el motor de planificación evalúe diferentes combinaciones sin necesidad de tener modelos precompilados para todas ellas. La red de evolución conjunta actúa como un \textbf{esqueleto} que se particulariza en tiempo de planificación con los procedimientos específicos de los recursos asignados.
```

---

## 📋 Estructura de la tabla de interacción

La tabla que mencionas en Excel es clave. Te sugiero presentarla como:

```latex
\begin{table}[ht]
	\centering
	\caption{Tabla de interacción entre redes para la ruta DIS-DIL.}
	\label{tab:interaccion_redes}
	\small
	\begin{tabular}{llll}
		\toprule
		\textbf{Red origen} & \textbf{Elemento origen} & \textbf{Red destino} & \textbf{Elemento destino} \\
		\midrule
		Red de dispersión & \texttt{Descargando} (transición final) & Red evolución & \texttt{Esperando por dilución} (lugar) \\
		Red evolución & \texttt{Esperando por dilución} (lugar) & Red de dilución & \texttt{Recibiendo base} (transición inicial) \\
		Red de dilución & \texttt{Descarga final} (transición final) & Red evolución & \texttt{Esperando por envasado} (lugar) \\
		\bottomrule
	\end{tabular}
\end{table}
```

Si tu tabla tiene más filas (por ejemplo, también defines la entrada a dispersión desde el lugar de espera anterior, o la salida hacia envasado), inclúyelas todas.

---

## 🎯 Resumen de figuras necesarias

| Figura | Contenido | Estado |
|--------|-----------|--------|
| `red_dispersion.png` | Red de paso del dispersor (16 lugares, 18 transiciones) | ✅ Debes tenerla en WoPeD |
| `red_dilucion.png` | Red de paso del diluidor (12 lugares, 14 transiciones) | ✅ Debes tenerla en WoPeD |
| `DIS-DILIntegracion.png` | Red de evolución conjunta (integración DIS-DIL) | ✅ Ya la tienes |
| `red_compuesta_dis_dil.png` | Red compuesta (refinamiento de ambas etapas) | ⚠️ Puedes generarla combinando las anteriores |

Para la última, puedes:
- Crear una composición visual en WoPeD (insertando una red dentro de otra)
- O presentar un diagrama conceptual que muestre cómo se conectan las tres redes

---

¿Quieres que te ayude a redactar la descripción de los lugares y transiciones específicas de tus redes? Si me compartes los nombres exactos que usaste en WoPeD, puedo adaptar el texto.