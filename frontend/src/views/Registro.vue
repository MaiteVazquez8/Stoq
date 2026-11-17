<template>
  <div class="ingreso">
    <header class="ingreso__barra">
      <RouterLink class="marca" :to="{ name: 'inicio' }" aria-label="Stoq, volver al inicio">
        <Marca variante="horizontal" :altura="28" />
      </RouterLink>

      <div class="ingreso__barra-acciones">
        <button type="button" class="enlace-tema" @click="alternarTema">
          <Icon :nombre="oscuro ? 'sol' : 'luna'" :tamano="14" />
          {{ oscuro ? 'Modo oscuro' : 'Modo claro' }}
        </button>
        <RouterLink class="enlace-volver" :to="{ name: 'inicio' }">
          <Icon nombre="flecha-izquierda" :tamano="16" />
          Volver al inicio
        </RouterLink>
      </div>
    </header>

    <div class="ingreso__cuerpo">
      <section class="ingreso__presentacion">
        <Marca variante="vertical" :altura="96" />
        <h1 class="ingreso__titulo">Tu stock merece un lugar más simple.</h1>
        <p class="ingreso__bajada">
          Creá tu cuenta y empezá ahora mismo: tus productos ordenados, tus movimientos
          en claro y nada de planillas.
        </p>
        <p class="ingreso__negocio">{{ negocio.etiqueta }}</p>
        <p class="texto-secundario">tu stock, en claro.</p>
      </section>

      <section class="ingreso__formulario">
        <h2 class="texto-seccion">Creá tu cuenta</h2>
        <p class="texto-secundario">Si tu negocio todavía no tiene un espacio en Stoq, empezá acá.</p>

        <Alert
          v-if="mensajeError"
          tipo="error"
          titulo="No pudimos crear tu cuenta"
          :mensaje="mensajeError"
        />

        <Alert
          v-if="mensajeExito"
          tipo="exito"
          titulo="Revisá tu correo"
          :mensaje="mensajeExito"
        />

        <form v-if="!mensajeExito" class="ingreso__form" novalidate @submit.prevent="registrar">
          <Input
            v-model="datos.nombre"
            etiqueta="Nombre"
            nombre="nombre-registro"
            tipo="text"
            placeholder="Maite Vázquez"
            autocomplete="name"
            :error="errores.nombre"
          />

          <Input
            v-model="datos.email"
            etiqueta="Correo electrónico"
            nombre="correo-registro"
            tipo="email"
            placeholder="usuario@empresa.com"
            autocomplete="username"
            :error="errores.email"
          />

          <Input
            v-model="datos.password"
            etiqueta="Contraseña"
            nombre="contrasena-registro"
            :tipo="mostrarContrasena ? 'text' : 'password'"
            placeholder="••••••••"
            autocomplete="new-password"
            :error="errores.password"
          />

          <Input
            v-model="datos.confirmar"
            etiqueta="Confirmá la contraseña"
            nombre="confirmar-contrasena-registro"
            :tipo="mostrarContrasena ? 'text' : 'password'"
            placeholder="••••••••"
            autocomplete="new-password"
            :error="errores.confirmar"
          />

          <label class="ingreso__mostrar fila">
            <input v-model="mostrarContrasena" type="checkbox" />
            Mostrar contraseña
          </label>

          <Button tipo="submit" bloque :cargando="cargando" texto-cargando="Creando tu cuenta…">
            Crear cuenta
          </Button>
        </form>

        <p v-if="!mensajeExito" class="ingreso__privacidad texto-secundario">
          Tu espacio queda listo al instante. El responsable del equipo define
          después quién hace qué dentro de Stoq.
        </p>

        <RouterLink class="ingreso__alternar" :to="{ name: 'ingresar' }">
          ¿Ya tenés cuenta? Ingresá acá
        </RouterLink>

        <p v-if="mensajeExito" class="ingreso__alternar">
          <RouterLink :to="{ name: 'ingresar' }">Volver a ingresar</RouterLink>
        </p>
      </section>
    </div>

    <footer class="ingreso__pie">Stoq · Gestión de stock · {{ oscuro ? 'Modo oscuro' : 'Modo claro' }}</footer>
  </div>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import Alert from '@/components/common/Alert.vue'
import Button from '@/components/common/Button.vue'
import Icon from '@/components/common/Icon.vue'
import Input from '@/components/common/Input.vue'
import Marca from '@/components/common/Marca.vue'
import { isDarkTheme, toggleTheme } from '@/services/store'
import { registrarUsuario } from '@/services/auth'
import { hayErrores } from '@/utils/validation'
import { negocio } from '@/data/business'

const router = useRouter()

const datos = reactive({ nombre: '', email: '', password: '', confirmar: '' })
const errores = reactive({ nombre: '', email: '', password: '', confirmar: '' })
const mensajeError = ref('')
const mensajeExito = ref('')
const cargando = ref(false)
const mostrarContrasena = ref(false)

const oscuro = computed(() => isDarkTheme.value)

const alternarTema = () => toggleTheme()

const PATRON_CONTRASENA = /^(?=.*[A-Za-z])(?=.*\d).{8,}$/

const validar = () => {
  errores.nombre = ''
  errores.email = ''
  errores.password = ''
  errores.confirmar = ''

  const resultado = {}

  if (!datos.nombre.trim()) {
    resultado.nombre = 'Ingresá tu nombre.'
  } else if (datos.nombre.trim().length < 2) {
    resultado.nombre = 'El nombre necesita al menos 2 caracteres.'
  }

  if (!datos.email.trim()) {
    resultado.email = 'Ingresá tu correo electrónico.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(datos.email.trim())) {
    resultado.email = 'Revisá el formato del correo. Ej.: maria@casanube.com.ar'
  }

  if (!datos.password) {
    resultado.password = 'Ingresá una contraseña.'
  } else if (!PATRON_CONTRASENA.test(datos.password)) {
    resultado.password = 'Usá al menos 8 caracteres, con una letra y un número.'
  }

  if (datos.confirmar !== datos.password) {
    resultado.confirmar = 'Las contraseñas no coinciden.'
  }

  Object.assign(errores, resultado)
  return !hayErrores(resultado)
}

const registrar = async () => {
  mensajeError.value = ''
  mensajeExito.value = ''

  if (!validar()) {
    mensajeError.value = 'Revisá los datos marcados para continuar.'
    return
  }

  cargando.value = true
  const respuesta = await registrarUsuario(datos)
  cargando.value = false

  if (!respuesta.success) {
    mensajeError.value = respuesta.error || 'Las credenciales no son válidas. Probá de nuevo.'
    return
  }

  if (respuesta.confirmacionPendiente) {
    // El proyecto exige confirmación de correo: mostrar aviso y no navegar
    mensajeExito.value = `Te enviamos un enlace de confirmación a ${datos.email.trim()}. Revisalo y después ingresá con tu contraseña.`
    return
  }

  // Sesión iniciada automáticamente (onAuthStateChange)
  router.push({ name: 'panel' })
}
</script>

<style scoped>
.ingreso {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: var(--superficie);
}

.ingreso__barra {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--esp-16);
  padding: var(--esp-16) var(--esp-24);
  border-bottom: var(--borde-base);
  flex-wrap: wrap;
}

.ingreso__barra-acciones { display: flex; align-items: center; gap: var(--esp-16); }

.ingreso__cuerpo {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  align-items: center;
}

.ingreso__presentacion {
  display: flex;
  flex-direction: column;
  gap: var(--esp-16);
  height: 100%;
  padding: var(--esp-64) var(--esp-48);
  background-color: var(--azul-50);
  justify-content: center;
}

.dark .ingreso__presentacion { background-color: var(--superficie); }
.dark .ingreso__bajada { color: var(--texto-secundario); }
.dark .ingreso__negocio { color: var(--azul-200); }

.ingreso__titulo { font-size: 44px; font-weight: 600; line-height: 1.2; }
.ingreso__bajada { font-size: 16px; color: var(--n-600); max-width: 460px; }
.ingreso__negocio { font-size: 15px; font-weight: 500; color: var(--azul-900); margin-top: var(--esp-16); }

.ingreso__formulario {
  display: flex;
  flex-direction: column;
  gap: var(--esp-16);
  width: 100%;
  max-width: 420px;
  margin: 0 auto;
  padding: var(--esp-48) var(--esp-24);
}

.ingreso__form { display: flex; flex-direction: column; gap: var(--esp-16); }
.ingreso__mostrar { font-size: 13px; color: var(--texto-secundario); }
.ingreso__mostrar input { accent-color: var(--azul-500); }
.ingreso__privacidad { font-size: 12px; line-height: 1.6; }
.ingreso__alternar { font-size: 14px; }

.ingreso__pie {
  padding: var(--esp-16) var(--esp-24) var(--esp-24);
  text-align: center;
  font-size: 13px;
  color: var(--texto-secundario);
}

@media (max-width: 900px) {
  .ingreso__cuerpo { grid-template-columns: minmax(0, 1fr); }
  .ingreso__presentacion { padding: var(--esp-32) var(--esp-24); }
  .ingreso__titulo { font-size: 34px; }
  .ingreso__formulario { padding: var(--esp-32) var(--esp-16); }
}
</style>
