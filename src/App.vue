<template>
  <div class="app-container">
    <header class="header">
      <h1>📊 Estadísticas de Alumnos</h1>
      <p>Sistema de visualización de alumnos por año (2020-2025)</p>
    </header>

    <main class="main-content">
      <div class="controls">
        <button @click="fetchData" class="btn-consultar" :disabled="loading">
          {{ loading ? 'Consultando...' : '📈 Consultar Datos' }}
        </button>
        
        <div class="info-card">
          <h3>📋 Información del Sistema</h3>
          <p><strong>Base de datos:</strong> dbalumno</p>
          <p><strong>Tabla:</strong> alumno</p>
          <p><strong>Campos:</strong> año (PK), primaria, secundaria</p>
          <p><strong>Tecnologías:</strong> Vue.js + Node.js + MySQL</p>
        </div>
      </div>

      <div v-if="error" class="error-message">
        ⚠️ {{ error }}
      </div>

      <div v-if="chartData.datasets.length > 0" class="chart-section">
        <div class="section-header">
          <h2>Gráfico de Barras - Distribución de Alumnos</h2>
          <div class="legend">
            <div class="legend-item">
              <span class="legend-color" style="background-color: rgba(54, 162, 235, 0.7)"></span>
              <span>Primaria</span>
            </div>
            <div class="legend-item">
              <span class="legend-color" style="background-color: rgba(255, 99, 132, 0.7)"></span>
              <span>Secundaria</span>
            </div>
          </div>
        </div>
        
        <!-- Usando el componente ChartComponent -->
        <ChartComponent :chart-data="chartData" />
        
        <div class="data-table">
          <h3>📄 Datos Obtenidos de la API</h3>
          <table>
            <thead>
              <tr>
                <th>Año</th>
                <th>Primaria</th>
                <th>Secundaria</th>
                <th>Total</th>
                <th>Crecimiento Anual</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in alumnos" :key="item.año">
                <td><strong>{{ item.año }}</strong></td>
                <td>{{ item.primaria.toLocaleString() }}</td>
                <td>{{ item.secundaria.toLocaleString() }}</td>
                <td><strong>{{ (item.primaria + item.secundaria).toLocaleString() }}</strong></td>
                <td>
                  <span v-if="index > 0" :class="getGrowthClass(item, index)">
                    {{ calculateGrowth(item, index) }}
                  </span>
                  <span v-else>-</span>
                </td>
              </tr>
              <tr class="total-row">
                <td><strong>Promedio</strong></td>
                <td>{{ averagePrimaria.toLocaleString() }}</td>
                <td>{{ averageSecundaria.toLocaleString() }}</td>
                <td><strong>{{ totalAverage.toLocaleString() }}</strong></td>
                <td>-</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div v-else-if="!loading" class="empty-state">
        <div class="empty-icon">📊</div>
        <h3>No hay datos para mostrar</h3>
        <p>Haz clic en "Consultar Datos" para obtener la información de alumnos</p>
        <button @click="fetchData" class="btn-consultar-empty">
          📈 Consultar Datos
        </button>
      </div>

      <div v-if="loading" class="loading-state">
        <div class="spinner"></div>
        <p>Consultando datos de la API...</p>
      </div>
    </main>

    <footer class="footer">
      <p>Sistema SPA desarrollado con Vue.js (Vite), Node.js (Express) y MySQL</p>
      <p class="footer-info">API: http://localhost:3000/api/alumnos | Componente: ChartComponent.vue</p>
    </footer>
  </div>
</template>

<script>
import { ref, reactive, onMounted, computed } from 'vue'
import axios from 'axios'
import ChartComponent from './components/ChartComponent.vue'

export default {
  name: 'App',
  components: {
    ChartComponent
  },
  setup() {
    const alumnos = ref([])
    const loading = ref(false)
    const error = ref('')
    
    const chartData = reactive({
      labels: [],
      datasets: []
    })

    // Métodos computados para estadísticas
    const averagePrimaria = computed(() => {
      if (alumnos.value.length === 0) return 0
      const total = alumnos.value.reduce((sum, item) => sum + item.primaria, 0)
      return Math.round(total / alumnos.value.length)
    })

    const averageSecundaria = computed(() => {
      if (alumnos.value.length === 0) return 0
      const total = alumnos.value.reduce((sum, item) => sum + item.secundaria, 0)
      return Math.round(total / alumnos.value.length)
    })

    const totalAverage = computed(() => {
      return averagePrimaria.value + averageSecundaria.value
    })

    const fetchData = async () => {
      loading.value = true
      error.value = ''
      
      try {
        const response = await axios.get('http://localhost:3000/api/alumnos')
        alumnos.value = response.data
        
        // Preparar datos para el gráfico
        chartData.labels = alumnos.value.map(item => item.año.toString())
        chartData.datasets = [
          {
            label: 'Primaria',
            data: alumnos.value.map(item => item.primaria),
            backgroundColor: 'rgba(54, 162, 235, 0.7)',
            borderColor: 'rgba(54, 162, 235, 1)',
            borderWidth: 2,
            borderRadius: 5,
            borderSkipped: false
          },
          {
            label: 'Secundaria',
            data: alumnos.value.map(item => item.secundaria),
            backgroundColor: 'rgba(255, 99, 132, 0.7)',
            borderColor: 'rgba(255, 99, 132, 1)',
            borderWidth: 2,
            borderRadius: 5,
            borderSkipped: false
          }
        ]
      } catch (err) {
        console.error('Error fetching data:', err)
        error.value = 'Error al obtener los datos. Asegúrate que la API esté corriendo en http://localhost:3000'
        
        // Datos de ejemplo si falla la API
        alumnos.value = [
          { año: 2020, primaria: 155, secundaria: 154 },
          { año: 2021, primaria: 128, secundaria: 456 },
          { año: 2022, primaria: 746, secundaria: 798 },
          { año: 2023, primaria: 568, secundaria: 944 },
          { año: 2024, primaria: 654, secundaria: 866 },
          { año: 2025, primaria: 698, secundaria: 985 }
        ]
        
        chartData.labels = alumnos.value.map(item => item.año.toString())
        chartData.datasets = [
          {
            label: 'Primaria',
            data: alumnos.value.map(item => item.primaria),
            backgroundColor: 'rgba(54, 162, 235, 0.7)',
            borderColor: 'rgba(54, 162, 235, 1)',
            borderWidth: 2
          },
          {
            label: 'Secundaria',
            data: alumnos.value.map(item => item.secundaria),
            backgroundColor: 'rgba(255, 99, 132, 0.7)',
            borderColor: 'rgba(255, 99, 132, 1)',
            borderWidth: 2
          }
        ]
      } finally {
        loading.value = false
      }
    }

    const calculateGrowth = (item, index) => {
      const prevItem = alumnos.value[index - 1]
      const prevTotal = prevItem.primaria + prevItem.secundaria
      const currentTotal = item.primaria + item.secundaria
      const growth = ((currentTotal - prevTotal) / prevTotal) * 100
      return `${growth > 0 ? '+' : ''}${growth.toFixed(1)}%`
    }

    const getGrowthClass = (item, index) => {
      const prevItem = alumnos.value[index - 1]
      const prevTotal = prevItem.primaria + prevItem.secundaria
      const currentTotal = item.primaria + item.secundaria
      const growth = currentTotal - prevTotal
      return growth > 0 ? 'growth-positive' : growth < 0 ? 'growth-negative' : 'growth-neutral'
    }

    // Cargar datos automáticamente al iniciar
    onMounted(() => {
      fetchData()
    })

    return {
      alumnos,
      chartData,
      loading,
      error,
      averagePrimaria,
      averageSecundaria,
      totalAverage,
      fetchData,
      calculateGrowth,
      getGrowthClass
    }
  }
}
</script>

<style>
/* Estilos anteriores se mantienen, agregamos algunos nuevos */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  text-align: center;
  padding: 2rem 0;
  background: linear-gradient(90deg, #4b6cb7 0%, #182848 100%);
  color: white;
  border-radius: 15px;
  margin-bottom: 2rem;
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.header p {
  opacity: 0.9;
  font-size: 1.1rem;
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: stretch;
  margin-bottom: 2rem;
  gap: 20px;
  flex-wrap: wrap;
}

.btn-consultar {
  padding: 15px 30px;
  font-size: 1.1rem;
  background: linear-gradient(90deg, #4776E6 0%, #8E54E9 100%);
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-width: 200px;
}

.btn-consultar:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 7px 14px rgba(0,0,0,0.2);
}

.btn-consultar:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.info-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  flex: 1;
  max-width: 400px;
}

.info-card h3 {
  color: #4b6cb7;
  margin-bottom: 15px;
  font-size: 1.2rem;
}

.info-card p {
  margin: 8px 0;
  font-size: 0.95rem;
}

.chart-section {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 15px;
}

.section-header h2 {
  color: #333;
  font-size: 1.8rem;
}

.legend {
  display: flex;
  gap: 20px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
}

.legend-color {
  width: 20px;
  height: 20px;
  border-radius: 4px;
  display: inline-block;
}

.data-table {
  margin-top: 3rem;
  overflow-x: auto;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.data-table h3 {
  margin-bottom: 1rem;
  color: #333;
  font-size: 1.4rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 1rem;
}

th, td {
  padding: 14px 16px;
  text-align: center;
  border-bottom: 1px solid #e0e0e0;
}

th {
  background: linear-gradient(90deg, #4776E6 0%, #8E54E9 100%);
  color: white;
  font-weight: 600;
  font-size: 0.95rem;
}

tr:hover {
  background-color: #f9f9f9;
}

.total-row {
  background-color: #f0f7ff;
  font-weight: bold;
}

.total-row td {
  border-top: 2px solid #4776E6;
}

.growth-positive {
  color: #2ecc71;
  font-weight: bold;
}

.growth-negative {
  color: #e74c3c;
  font-weight: bold;
}

.growth-neutral {
  color: #7f8c8d;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  margin: 2rem 0;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  opacity: 0.6;
}

.empty-state h3 {
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 1.5rem;
}

.empty-state p {
  color: #666;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.btn-consultar-empty {
  padding: 12px 24px;
  font-size: 1rem;
  background: linear-gradient(90deg, #4776E6 0%, #8E54E9 100%);
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-consultar-empty:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 10px rgba(0,0,0,0.2);
}

.loading-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.spinner {
  border: 4px solid #f3f3f3;
  border-top: 4px solid #4776E6;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin: 0 auto 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.error-message {
  background: #ffebee;
  color: #c62828;
  padding: 1rem 1.5rem;
  border-radius: 10px;
  margin-bottom: 2rem;
  border-left: 5px solid #c62828;
  display: flex;
  align-items: center;
  gap: 10px;
}

.footer {
  text-align: center;
  padding: 1.5rem;
  margin-top: 2rem;
  color: #666;
  border-top: 1px solid #ddd;
  font-size: 0.9rem;
}

.footer-info {
  font-size: 0.8rem;
  color: #888;
  margin-top: 0.5rem;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
  }
  
  .info-card {
    max-width: 100%;
  }
  
  .header h1 {
    font-size: 1.8rem;
  }
  
  .section-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .legend {
    align-self: flex-start;
  }
  
  th, td {
    padding: 10px 12px;
    font-size: 0.9rem;
  }
}

@media (max-width: 480px) {
  .header h1 {
    font-size: 1.5rem;
  }
  
  .header p {
    font-size: 1rem;
  }
  
  .btn-consultar {
    width: 100%;
  }
}
</style>