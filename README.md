# Orden-de-compra-Django-nivel-basico
¡Claro que sí! Aquí tienes una guía completa y detallada para desarrollar el proyecto de Órdenes de Compra con Django y Bootstrap, especialmente diseñada para estudiantes de preparatoria con un nivel principiante.

---

### **Proyecto: Sistema de Órdenes de Compra con Django**

Este tutorial te guiará paso a paso para crear una aplicación web funcional que permite crear, listar y generar PDFs de órdenes de compra.

#### **Estructura de Carpetas y Archivos del Proyecto**

Antes de empezar, así es como se verá nuestro proyecto al finalizar. Esta estructura te ayudará a organizarte.

```
Orden_compra/
├── Backend_orden_compra/
│   ├── Backend_orden_compra/
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── app_orden_compra/
│   │   ├── migrations/
│   │   ├── static/
│   │   │   └── css/
│   │   │       └── style.css (Opcional, para estilos personalizados)
│   │   ├── templates/
│   │   │   ├── base.html
│   │   │   ├── crear_orden_compra.html
│   │   │   ├── footer.html
│   │   │   ├── generar_pdf_orden.html
│   │   │   ├── header.html
│   │   │   └── listado_compras.html
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── tests.py
│   │   ├── urls.py
│   │   └── views.py
│   ├── manage.py
│   └── db.sqlite3
├── requirements.txt
└── venv/
```

---

### **Procedimiento Detallado**

#### **1. Objetivo del Proyecto**
El objetivo es construir una aplicación web para gestionar órdenes de compra. Los usuarios podrán crear órdenes añadiendo productos dinámicamente, ver un listado de todas las órdenes creadas y exportar cualquier orden a un archivo PDF. Este proyecto es ideal para aprender los fundamentos de Django, la interacción con bases de datos y la creación de interfaces de usuario con Bootstrap.

#### **2. Crear el Entorno Virtual y Activarlo**
Un entorno virtual es una carpeta que contiene una instalación de Python independiente. Esto nos permite instalar librerías para un proyecto sin afectar a otros.

*   **Explicación:** Imagina que tienes una caja de herramientas para cada proyecto. Si necesitas un martillo especial (una librería) para un proyecto, lo pones en su caja sin mezclarlo con las herramientas de otros.

*   **Instrucciones:**
    1.  Abre la terminal o línea de comandos.
    2.  Navega a la carpeta donde guardarás tu proyecto (Ej: `Documentos/Proyectos`).
    3.  Crea la carpeta principal del proyecto: `mkdir Orden_compra` y entra en ella: `cd Orden_compra`.
    4.  Crea el entorno virtual. Lo llamaremos `venv`.
        ```bash
        python -m venv venv
        ```
    5.  Activa el entorno virtual. El comando cambia según tu sistema operativo:
        *   **En Windows:**
            ```bash
            venv\Scripts\activate
            ```
        *   **En macOS o Linux:**
            ```bash
            source venv/bin/activate
            ```
    *   Verás `(venv)` al inicio de la línea de tu terminal, indicando que el entorno está activo.

#### **3. Seleccionar el Intérprete de Python (Para Editores como VS Code)**
*   **Explicación:** Tu editor de código necesita saber qué "versión" de Python usar. Debemos decirle que use la que está dentro de nuestro entorno virtual `venv`.
*   **Instrucciones:**
    1.  Abre la carpeta `Orden_compra` en tu editor de código (como Visual Studio Code).
    2.  Usa el atajo `Ctrl+Shift+P` (o `Cmd+Shift+P` en Mac) para abrir la paleta de comandos.
    3.  Escribe `Python: Select Interpreter`.
    4.  Elige el intérprete que incluya la ruta a tu carpeta `venv`. Se verá algo como `./venv/bin/python`.

#### **4. Instalar Django y Librerías Requeridas**
*   **Explicación:** Ahora instalaremos las "herramientas" que necesitamos: Django (el framework principal) y una librería para crear PDFs a partir de HTML.
*   **Instrucciones:** Con el entorno virtual activo, ejecuta el siguiente comando:
    ```bash
    pip install Django xhtml2pdf
    ```

#### **5. Crear el Proyecto y la Aplicación de Django**
*   **Explicación:** En Django, un "proyecto" es el sitio web completo. Una "aplicación" es un componente del sitio que hace una tarea específica (como gestionar órdenes de compra).
*   **Instrucciones:**
    1.  Crea el proyecto Django. El `.` al final evita crear una carpeta extra.
        ```bash
        django-admin startproject Backend_orden_compra .
        ```
    2.  Crea la aplicación para las órdenes de compra.
        ```bash
        python manage.py startapp app_orden_compra
        ```

#### **6. Crear Carpetas `static` y `templates`**
*   **Explicación:**
    *   `templates`: Guarda los archivos HTML que el usuario verá.
    *   `static`: Guarda archivos como CSS, JavaScript e imágenes.
*   **Instrucciones:** Dentro de la carpeta `app_orden_compra`, crea estas dos carpetas.

#### **7. Configuración del Proyecto (`settings.py` y `urls.py`)**

*   **Explicación:** Debemos decirle a Django que nuestra nueva aplicación existe y dónde encontrar sus archivos.

*   **Instrucciones para `Backend_orden_compra/settings.py`:**
    1.  Abre el archivo `Backend_orden_compra/settings.py`.
    2.  **Registra la aplicación:** Añade `'app_orden_compra'` a la lista `INSTALLED_APPS`.
        ```python
        INSTALLED_APPS = [
            'django.contrib.admin',
            'django.contrib.auth',
            'django.contrib.contenttypes',
            'django.contrib.sessions',
            'django.contrib.messages',
            'django.contrib.staticfiles',
            'app_orden_compra', # <-- Añadir esta línea
        ]
        ```
    3.  **Configura las plantillas (templates):** Dile a Django dónde buscar la carpeta `templates`. Modifica la sección `TEMPLATES`.
        ```python
        import os # Asegúrate que 'import os' esté al inicio del archivo

        TEMPLATES = [
            {
                'BACKEND': 'django.template.backends.django.DjangoTemplates',
                'DIRS': [os.path.join(BASE_DIR, 'app_orden_compra/templates')], # <-- Añadir esta línea
                'APP_DIRS': True,
                'OPTIONS': {
                    'context_processors': [
                        'django.template.context_processors.debug',
                        'django.template.context_processors.request',
                        'django.contrib.auth.context_processors.auth',
                        'django.contrib.messages.context_processors.messages',
                    ],
                },
            },
        ]
        ```

*   **Instrucciones para `Backend_orden_compra/urls.py`:**
    1.  Abre `Backend_orden_compra/urls.py`.
    2.  **Incluye las URLs de la aplicación:** Configúralo para que todas las peticiones a la página principal sean manejadas por nuestra aplicación.
        ```python
        from django.contrib import admin
        from django.urls import path, include # <-- Importar 'include'

        urlpatterns = [
            path('admin/', admin.site.urls),
            path('', include('app_orden_compra.urls')), # <-- Añadir esta línea
        ]
        ```

#### **8. Crear los Modelos (`models.py`)**
*   **Explicación:** Los modelos son la representación en código de las tablas de nuestra base de datos. Ya nos los proporcionaste.
*   **Instrucciones:** Abre `app_orden_compra/models.py` y pega el siguiente código.

```python
# app_orden_compra/models.py

from django.db import models
from decimal import Decimal

class OrdenCompra(models.Model):
    ESTADO_CHOICES = [
        ('Pendiente', 'Pendiente'),
        ('Aprobada', 'Aprobada'),
        ('Rechazada', 'Rechazada'),
        ('Finalizada', 'Finalizada'),
    ]

    numero_de_compra = models.CharField(max_length=20, unique=True, null=True, blank=True)
    fecha_creacion = models.DateTimeField(auto_now_add=True)
    estado = models.CharField(max_length=50, choices=ESTADO_CHOICES, default='Pendiente')
    subtotal = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    iva_total = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    total_pagar = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)

    def __str__(self):
        return f"Orden {self.numero_de_compra or self.id}"

    class Meta:
        db_table = 'ordenes_compra'
        ordering = ['-fecha_creacion']

class DetalleOrdenCompra(models.Model):
    orden_compra = models.ForeignKey(OrdenCompra, on_delete=models.CASCADE, related_name='detalles', null=True, blank=True)
    descripcion = models.CharField(max_length=255)
    cantidad = models.DecimalField(max_digits=10, decimal_places=2)
    iva = models.DecimalField(max_digits=5, decimal_places=2, default=Decimal('0.00'))
    precio_unitario = models.DecimalField(max_digits=10, decimal_places=2)

    def __str__(self):
        return f"{self.descripcion} - {self.cantidad} unidades"

    class Meta:
        db_table = 'detalle_orden_compra'
```

#### **9. Realizar las Migraciones**
*   **Explicación:** Las migraciones son los comandos que leen tus modelos y crean o actualizan las tablas en la base de datos `db.sqlite3`.
*   **Instrucciones:**
    1.  Crea los archivos de migración:
        ```bash
        python manage.py makemigrations
        ```
    2.  Aplica los cambios a la base de datos:
        ```bash
        python manage.py migrate
        ```

#### **10. Crear las Vistas (`views.py`)**
*   **Explicación:** Las vistas contienen la lógica de la aplicación. Reciben una petición del usuario, procesan datos (consultan la base de datos, hacen cálculos) y devuelven una respuesta (normalmente una página HTML).
*   **Instrucciones:** Abre `app_orden_compra/views.py` y pega el siguiente código. Los comentarios explican cada parte.

```python
# app_orden_compra/views.py

from django.shortcuts import render, redirect, get_object_or_404
from .models import OrdenCompra, DetalleOrdenCompra
from decimal import Decimal
from django.db import transaction

# Para generar PDF
from django.http import HttpResponse
from django.template.loader import get_template
from xhtml2pdf import pisa

def crear_orden_compra(request):
    if request.method == 'POST':
        # Envolver todo el proceso en una transacción atómica
        # Si algo falla, todos los cambios en la BD se deshacen.
        with transaction.atomic():
            # 1. Crear la Orden de Compra principal (aún sin totales)
            nueva_orden = OrdenCompra.objects.create()

            # 2. Obtener los datos de los productos del formulario
            # request.POST.getlist obtiene todos los valores con el mismo 'name'
            descripciones = request.POST.getlist('descripcion')
            cantidades = request.POST.getlist('cantidad')
            ivas = request.POST.getlist('iva')
            precios = request.POST.getlist('precio_unitario')

            # Variables para calcular los totales
            subtotal_calculado = Decimal('0.00')
            iva_total_calculado = Decimal('0.00')

            # 3. Recorrer cada producto y crear su detalle
            for i in range(len(descripciones)):
                # Ignorar filas vacías que podrían enviarse
                if descripciones[i] and cantidades[i] and precios[i]:
                    cantidad = Decimal(cantidades[i])
                    precio = Decimal(precios[i])
                    iva_porcentaje = Decimal(ivas[i]) if ivas[i] else Decimal('0.00')

                    # Calcular total del ítem y su IVA
                    total_item_sin_iva = cantidad * precio
                    iva_item = total_item_sin_iva * (iva_porcentaje / Decimal('100'))
                    
                    # Acumular para los totales de la orden
                    subtotal_calculado += total_item_sin_iva
                    iva_total_calculado += iva_item

                    # Crear el objeto DetalleOrdenCompra
                    DetalleOrdenCompra.objects.create(
                        orden_compra=nueva_orden,
                        descripcion=descripciones[i],
                        cantidad=cantidad,
                        iva=iva_porcentaje,
                        precio_unitario=precio,
                    )
            
            # 4. Actualizar la orden principal con los totales calculados
            nueva_orden.subtotal = subtotal_calculado
            nueva_orden.iva_total = iva_total_calculado
            nueva_orden.total_pagar = subtotal_calculado + iva_total_calculado
            
            # Generar el número de orden formateado (ej: 0009)
            nueva_orden.numero_de_compra = str(nueva_orden.id).zfill(4)
            
            nueva_orden.save()

        return redirect('listado_compras')

    # Si es un método GET (la primera vez que se carga la página)
    # Obtenemos el ID del último objeto para sugerir el siguiente número
    ultima_orden = OrdenCompra.objects.order_by('id').last()
    siguiente_numero = (ultima_orden.id + 1) if ultima_orden else 1
    numero_orden_sugerido = str(siguiente_numero).zfill(4)

    context = {
        'numero_orden_sugerido': numero_orden_sugerido
    }
    return render(request, 'crear_orden_compra.html', context)

def listado_compras(request):
    ordenes = OrdenCompra.objects.all()
    context = {
        'ordenes': ordenes
    }
    return render(request, 'listado_compras.html', context)

def generar_pdf_orden(request, orden_id):
    # Obtener la orden o mostrar un error 404 si no existe
    orden = get_object_or_404(OrdenCompra, id=orden_id)

    # Cargar la plantilla HTML que usaremos para el PDF
    template_path = 'generar_pdf_orden.html'
    template = get_template(template_path)
    
    # Contexto con los datos de la orden para la plantilla
    context = {
        'orden': orden,
        'detalles': orden.detalles.all()
    }

    # Renderizar el HTML con el contexto
    html = template.render(context)

    # Crear la respuesta HTTP con el tipo de contenido para PDF
    response = HttpResponse(content_type='application/pdf')
    # Esto hace que el PDF se descargue con un nombre específico
    # response['Content-Disposition'] = f'attachment; filename="orden_{orden.numero_de_compra}.pdf"' 
    # Esto hace que se muestre en el navegador
    response['Content-Disposition'] = f'inline; filename="orden_{orden.numero_de_compra}.pdf"'

    # Generar el PDF
    pisa_status = pisa.CreatePDF(html, dest=response)

    # Si hubo un error, devolver un mensaje
    if pisa_status.err:
       return HttpResponse('Hubo un error al generar el PDF <pre>' + html + '</pre>')
    return response

```

#### **11. Crear las URLs de la Aplicación (`urls.py`)**
*   **Explicación:** Debemos crear un archivo `urls.py` dentro de nuestra aplicación para manejar las rutas específicas (crear, listar, generar PDF).
*   **Instrucciones:**
    1.  Crea un nuevo archivo llamado `urls.py` dentro de la carpeta `app_orden_compra`.
    2.  Pega el siguiente código:

```python
# app_orden_compra/urls.py

from django.urls import path
from . import views

urlpatterns = [
    # La página principal será para crear una nueva orden
    path('', views.crear_orden_compra, name='crear_orden_compra'),
    # Página para ver todas las órdenes
    path('lista/', views.listado_compras, name='listado_compras'),
    # URL para generar el PDF de una orden específica por su ID
    path('pdf/<int:orden_id>/', views.generar_pdf_orden, name='generar_pdf_orden'),
]
```

#### **12. Crear las Plantillas HTML**
*   **Explicación:** Ahora crearemos los archivos HTML que forman la interfaz de usuario. Usaremos **Bootstrap** para que se vean bien sin mucho esfuerzo, y la **herencia de plantillas** de Django para no repetir código.

*   **Instrucciones:** Crea los siguientes archivos dentro de la carpeta `app_orden_compra/templates/`.

**1. `base.html` (La plantilla principal)**
Este archivo contiene la estructura común a todas las páginas (el esqueleto).

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Sistema de Órdenes{% endblock %}</title>
    <!-- Bootstrap CSS desde un CDN (Content Delivery Network) -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
    <style>
        body { background-color: #f8f9fa; }
        .container { max-width: 960px; }
        .card { border: none; box-shadow: 0 0.5rem 1rem rgba(0,0,0,.1); }
    </style>
</head>
<body>
    {% include 'header.html' %}

    <main class="container mt-4 mb-5">
        {% block content %}
        <!-- El contenido específico de cada página irá aquí -->
        {% endblock %}
    </main>

    {% include 'footer.html' %}
    
    <!-- Bootstrap JS (necesario para algunos componentes) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    {% block scripts %}
    <!-- Scripts específicos de cada página irán aquí -->
    {% endblock %}
</body>
</html>
```

**2. `header.html` (El encabezado)**

```html
<header class="bg-white shadow-sm">
    <div class="container d-flex justify-content-between align-items-center py-3">
        <a href="{% url 'crear_orden_compra' %}" class="d-flex align-items-center text-dark text-decoration-none">
            <i class="bi bi-shop-window fs-2 me-2"></i>
            <h1 class="h4 mb-0">Gestor de Órdenes</h1>
        </a>
        <a href="{% url 'listado_compras' %}" class="btn btn-outline-primary">
            <i class="bi bi-list-ul me-1"></i> Ver Listado
        </a>
    </div>
</header>
```

**3. `footer.html` (El pie de página)**

```html
<footer class="bg-light text-center text-muted py-3 fixed-bottom">
    <div class="container">
        <p class="mb-0">&copy; 2025 Mi Empresa. Proyecto para estudiantes.</p>
    </div>
</footer>
```

**4. `crear_orden_compra.html` (El formulario de creación)**
Este es el archivo más complejo, ya que incluye JavaScript para la funcionalidad dinámica.

```html
{% extends 'base.html' %}

{% block title %}Crear Orden de Compra{% endblock %}

{% block content %}
<div class="card p-4">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h2 class="h3">Crear Orden de Compra</h2>
        <span class="fs-5">N° Orden: <strong class="text-primary">{{ numero_orden_sugerido }}</strong></span>
    </div>

    <form method="POST" id="orden-form">
        {% csrf_token %}
        
        <div id="items-container">
            <!-- La primera fila de producto -->
            <div class="row item-row mb-3 align-items-end">
                <div class="col-md-4">
                    <label class="form-label">Descripción del producto</label>
                    <input type="text" name="descripcion" class="form-control" required>
                </div>
                <div class="col-md-2">
                    <label class="form-label">Cantidad</label>
                    <input type="number" name="cantidad" class="form-control calc-field" value="1" min="0" step="0.01" required>
                </div>
                <div class="col-md-2">
                    <label class="form-label">IVA (%)</label>
                    <input type="number" name="iva" class="form-control calc-field" value="19" min="0" step="0.01" required>
                </div>
                <div class="col-md-2">
                    <label class="form-label">Precio Unit.</label>
                    <input type="number" name="precio_unitario" class="form-control calc-field" value="0" min="0" step="0.01" required>
                </div>
                <div class="col-md-2">
                    <!-- El botón para borrar no se muestra en la primera fila -->
                </div>
            </div>
        </div>

        <button type="button" id="add-item-btn" class="btn btn-success mb-4">
            <i class="bi bi-plus-circle me-1"></i> Agregar Producto
        </button>

        <hr>

        <div class="row justify-content-end">
            <div class="col-md-4">
                <div class="d-flex justify-content-between">
                    <span>Subtotal:</span>
                    <strong id="subtotal">0.00</strong>
                </div>
                <div class="d-flex justify-content-between">
                    <span>IVA Total (%):</span>
                    <strong id="iva-total">0.00</strong>
                </div>
                <hr>
                <div class="d-flex justify-content-between fs-4">
                    <strong>Total a Pagar:</strong>
                    <strong id="total-pagar" class="text-primary">0.00</strong>
                </div>
            </div>
        </div>

        <div class="text-center mt-4">
            <button type="submit" class="btn btn-primary btn-lg">
                <i class="bi bi-check-circle me-1"></i> Crear nueva orden
            </button>
        </div>
    </form>
</div>
{% endblock %}

{% block scripts %}
<script>
document.addEventListener('DOMContentLoaded', function () {
    const itemsContainer = document.getElementById('items-container');
    const addItemBtn = document.getElementById('add-item-btn');

    // Función para agregar una nueva fila de producto
    addItemBtn.addEventListener('click', function () {
        const newItemRow = document.createElement('div');
        newItemRow.classList.add('row', 'item-row', 'mb-3', 'align-items-end');
        newItemRow.innerHTML = `
            <div class="col-md-4">
                <input type="text" name="descripcion" class="form-control" required>
            </div>
            <div class="col-md-2">
                <input type="number" name="cantidad" class="form-control calc-field" value="1" min="0" step="0.01" required>
            </div>
            <div class="col-md-2">
                <input type="number" name="iva" class="form-control calc-field" value="19" min="0" step="0.01" required>
            </div>
            <div class="col-md-2">
                <input type="number" name="precio_unitario" class="form-control calc-field" value="0" min="0" step="0.01" required>
            </div>
            <div class="col-md-2">
                <button type="button" class="btn btn-danger remove-item-btn">
                    <i class="bi bi-trash"></i> Borrar
                </button>
            </div>
        `;
        itemsContainer.appendChild(newItemRow);
    });

    // Función para eliminar una fila de producto
    itemsContainer.addEventListener('click', function (e) {
        if (e.target && e.target.classList.contains('remove-item-btn')) {
            e.target.closest('.item-row').remove();
            updateTotals(); // Actualizar totales al borrar
        }
    });

    // Función para calcular y actualizar los totales
    function updateTotals() {
        let subtotal = 0;
        let ivaTotal = 0;
        
        document.querySelectorAll('.item-row').forEach(row => {
            const cantidad = parseFloat(row.querySelector('[name="cantidad"]').value) || 0;
            const precio = parseFloat(row.querySelector('[name="precio_unitario"]').value) || 0;
            const iva = parseFloat(row.querySelector('[name="iva"]').value) || 0;
            
            const itemSubtotal = cantidad * precio;
            const itemIva = itemSubtotal * (iva / 100);
            
            subtotal += itemSubtotal;
            ivaTotal += itemIva;
        });

        const totalPagar = subtotal + ivaTotal;
        
        document.getElementById('subtotal').textContent = subtotal.toFixed(2);
        document.getElementById('iva-total').textContent = ivaTotal.toFixed(2);
        document.getElementById('total-pagar').textContent = totalPagar.toFixed(2);
    }

    // Escuchar cambios en cualquier campo de cálculo para actualizar totales
    itemsContainer.addEventListener('input', function (e) {
        if (e.target && e.target.classList.contains('calc-field')) {
            updateTotals();
        }
    });

    // Calcular totales al cargar la página por si hay valores iniciales
    updateTotals();
});
</script>
{% endblock %}
```

**5. `listado_compras.html` (La tabla con todas las órdenes)**

```html
{% extends 'base.html' %}

{% block title %}Listado de Órdenes de Compra{% endblock %}

{% block content %}
<div class="card p-4">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h2 class="h3">Listado de Órdenes de Compra</h2>
        <a href="{% url 'crear_orden_compra' %}" class="btn btn-primary">
            <i class="bi bi-plus-lg"></i> Nueva Orden
        </a>
    </div>

    <div class="table-responsive">
        <table class="table table-striped table-hover">
            <thead class="table-dark">
                <tr>
                    <th>N° Orden</th>
                    <th>Fecha Creación</th>
                    <th>Estado</th>
                    <th>Subtotal</th>
                    <th>IVA Total</th>
                    <th>Total Pagar</th>
                    <th>Acciones</th>
                </tr>
            </thead>
            <tbody>
                {% for orden in ordenes %}
                <tr>
                    <td>{{ orden.numero_de_compra }}</td>
                    <td>{{ orden.fecha_creacion|date:"d/m/Y H:i" }}</td>
                    <td><span class="badge bg-warning text-dark">{{ orden.estado }}</span></td>
                    <td>{{ orden.subtotal|floatformat:2 }}</td>
                    <td>{{ orden.iva_total|floatformat:2 }}</td>
                    <td><strong>{{ orden.total_pagar|floatformat:2 }}</strong></td>
                    <td>
                        <a href="{% url 'generar_pdf_orden' orden.id %}" class="btn btn-sm btn-info" title="Generar PDF" target="_blank">
                            <i class="bi bi-file-earmark-pdf"></i>
                        </a>
                    </td>
                </tr>
                {% empty %}
                <tr>
                    <td colspan="7" class="text-center">No hay órdenes de compra registradas.</td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
</div>
{% endblock %}
```

**6. `generar_pdf_orden.html` (La plantilla para el PDF)**
Este es un HTML simple, sin `extends`, diseñado para ser convertido a PDF.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Orden de Compra {{ orden.numero_de_compra }}</title>
    <style>
        @page {
            size: a4 portrait;
            @frame header_frame {
                -pdf-frame-content: header_content;
                left: 50pt; top: 50pt; width: 512pt; height: 100pt;
            }
            @frame content_frame {
                left: 50pt; top: 150pt; width: 512pt; height: 600pt;
            }
            @frame footer_frame {
                -pdf-frame-content: footer_content;
                left: 50pt; top: 772pt; width: 512pt; height: 20pt;
            }
        }
        body { font-family: 'Helvetica', 'Arial', sans-serif; color: #333; font-size: 10pt; }
        h1 { font-size: 24pt; text-align: center; margin: 0; }
        h2 { font-size: 18pt; margin-bottom: 20px; }
        .header-info { text-align: center; margin-bottom: 20px; }
        .order-details { margin-bottom: 20px; }
        .order-details p { margin: 2px 0; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        th { background-color: #f2f2f2; font-weight: bold; }
        .text-right { text-align: right; }
        .totals { float: right; width: 40%; }
        .totals table { width: 100%; }
        .totals td { border: none; }
    </style>
</head>
<body>

    <div id="header_content">
        <div class="header-info">
            <h1>[Nombre de tu Empresa]</h1>
            <p>[Tu NIT/RUT] - [Tu Dirección] - Tel: [Tu Teléfono]</p>
        </div>
        <h2>Orden de Compra</h2>
    </div>

    <div id="footer_content">
        Página <pdf:pagecount /> de <pdf:pagecount />
    </div>

    <div class="order-details">
        <p><strong>Número:</strong> {{ orden.numero_de_compra }}</p>
        <p><strong>Fecha:</strong> {{ orden.fecha_creacion|date:"d/m/Y" }}</p>
        <p><strong>Estado:</strong> {{ orden.estado }}</p>
    </div>

    <table>
        <thead>
            <tr>
                <th>Descripción</th>
                <th class="text-right">Cant.</th>
                <th class="text-right">P. Unit.</th>
                <th class="text-right">IVA (%)</th>
                <th class="text-right">Total Ítem</th>
            </tr>
        </thead>
        <tbody>
            {% for item in detalles %}
            <tr>
                <td>{{ item.descripcion }}</td>
                <td class="text-right">{{ item.cantidad|floatformat:2 }}</td>
                <td class="text-right">{{ item.precio_unitario|floatformat:2 }}</td>
                <td class="text-right">{{ item.iva|floatformat:0 }}%</td>
                {% with total_item=item.cantidad|add:0 %}{% with total_iva=item.precio_unitario|add:0|mul:item.cantidad|add:0|mul:item.iva|add:0|div:100 %}
                <td class="text-right">{{ item.precio_unitario|add:0|mul:item.cantidad|add:0|add:total_iva|floatformat:2 }}</td>
                {% endwith %}{% endwith %}
            </tr>
            {% endfor %}
        </tbody>
    </table>

    <div class="totals">
        <table>
            <tr>
                <td><strong>Subtotal:</strong></td>
                <td class="text-right">{{ orden.subtotal|floatformat:2 }}</td>
            </tr>
            <tr>
                <td><strong>IVA Total:</strong></td>
                <td class="text-right">{{ orden.iva_total|floatformat:2 }}</td>
            </tr>
            <tr>
                <td><strong>Total a Pagar:</strong></td>
                <td class="text-right"><strong>{{ orden.total_pagar|floatformat:2 }}</strong></td>
            </tr>
        </table>
    </div>

</body>
</html>

```

#### **13. Ejecutar el Servidor**
*   **Explicación:** Es hora de ver nuestro trabajo en acción. Este comando inicia un servidor web de desarrollo en tu computadora.
*   **Instrucciones:**
    ```bash
    python manage.py runserver
    ```
    *   Abre tu navegador y ve a `http://127.0.0.1:8000/`. Deberías ver el formulario para crear una nueva orden de compra.

#### **14. Crear archivo de requerimientos (`requirements.txt`)**
*   **Explicación:** Este archivo es una lista de todas las librerías que tu proyecto necesita. Es muy útil si quieres compartir tu proyecto con otros o desplegarlo en un servidor real.
*   **Instrucciones:** Para crearlo, ejecuta:
    ```bash
    pip freeze > requirements.txt
    ```

---

### **Secciones Finales**

#### **Glosario de Términos**

*   **Django:** Un framework de alto nivel para Python que facilita la creación de sitios web complejos de forma rápida y segura.
*   **Framework:** Un conjunto de herramientas y librerías que te dan una estructura base para construir una aplicación.
*   **Entorno Virtual (venv):** Un espacio aislado para instalar librerías de Python para un proyecto específico, evitando conflictos.
*   **pip:** El gestor de paquetes de Python, usado para instalar librerías como Django.
*   **Modelo (Model):** Una clase de Python que representa una tabla en la base de datos. Django la usa para leer y escribir datos.
*   **Vista (View):** Una función o clase en Python que maneja la lógica de negocio. Recibe peticiones web y devuelve respuestas.
*   **Plantilla (Template):** Un archivo HTML con sintaxis especial de Django que permite mostrar datos dinámicos.
*   **ORM (Object-Relational Mapping):** La "magia" de Django que te permite interactuar con la base de datos usando objetos de Python en lugar de escribir SQL.
*   **Migración:** Un archivo que describe los cambios a realizar en la estructura de la base de datos (crear tablas, añadir columnas, etc.).
*   **Bootstrap:** Un popular framework de CSS y JavaScript para crear interfaces de usuario atractivas y responsivas (que se adaptan a móviles y escritorio).
*   **CRUD:** Acrónimo de **C**reate (Crear), **R**ead (Leer/Listar), **U**pdate (Actualizar), **D**elete (Borrar), las operaciones básicas en la gestión de datos.
*   **SQLite3:** Una base de datos ligera que viene incluida con Python. Guarda toda la base de datos en un solo archivo (`db.sqlite3`).

#### **Tecnologías Utilizadas**

*   **Backend (Lado del servidor):**
    *   **Lenguaje:** Python
    *   **Framework:** Django
    *   **Base de Datos:** SQLite3
    *   **Librería PDF:** xhtml2pdf
*   **Frontend (Lado del cliente/navegador):**
    *   **Estructura:** HTML5
    *   **Estilos:** CSS3, Bootstrap 5
    *   **Interactividad:** JavaScript

#### **Resumen del Proyecto**

Hemos construido una aplicación web completa con Django que resuelve un problema real: la gestión de órdenes de compra. El proyecto abarca desde la configuración inicial del entorno y la estructura de Django hasta la creación de modelos de datos, el procesamiento de formularios, la lógica de negocio en las vistas y la generación de una interfaz de usuario limpia con Bootstrap. Además, se implementó una funcionalidad avanzada como la generación de documentos PDF, demostrando la capacidad de Django para integrarse con otras librerías y crear aplicaciones robustas y funcionales.

#### **Links de Referencias**

*   **Documentación oficial de Django:** [https://docs.djangoproject.com/en/stable/](https://docs.djangoproject.com/en/stable/)
*   **Documentación oficial de Bootstrap:** [https://getbootstrap.com/docs/5.3/getting-started/introduction/](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
*   **Documentación de xhtml2pdf:** [https://xhtml2pdf.readthedocs.io/en/latest/](https://xhtml2pdf.readthedocs.io/en/latest/)
*   **Tutorial de Mozilla sobre Django (muy recomendado para principiantes):** [https://developer.mozilla.org/es/docs/Learn/Server-side/Django](https://developer.mozilla.org/es/docs/Learn/Server-side/Django)
