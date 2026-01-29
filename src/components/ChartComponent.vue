<template>
  <div class="chart-container">
    <canvas ref="chartCanvas"></canvas>
  </div>
</template>

<script>
import { ref, onMounted, watch, nextTick } from 'vue'
import Chart from 'chart.js/auto'

export default {
  name: 'ChartComponent',
  props: {
    chartData: {
      type: Object,
      required: true,
      default: () => ({
        labels: [],
        datasets: []
      })
    }
  },
  setup(props) {
    const chartCanvas = ref(null)
    let chartInstance = null

    const renderChart = () => {
      // Destruir gráfico anterior si existe
      if (chartInstance) {
        chartInstance.destroy()
      }

      // Crear nuevo gráfico si tenemos datos y un canvas
      if (chartCanvas.value && props.chartData.labels.length > 0) {
        const ctx = chartCanvas.value.getContext('2d')
        
        chartInstance = new Chart(ctx, {
          type: 'bar',
          data: props.chartData,
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: {
                position: 'top',
                labels: {
                  font: {
                    size: 14
                  }
                }
              },
              title: {
                display: true,
                text: 'Cantidad de Alumnos por Año',
                font: {
                  size: 16,
                  weight: 'bold'
                }
              },
              tooltip: {
                mode: 'index',
                intersect: false
              }
            },
            scales: {
              y: {
                beginAtZero: true,
                title: {
                  display: true,
                  text: 'Cantidad de Alumnos',
                  font: {
                    size: 14,
                    weight: 'bold'
                  }
                },
                ticks: {
                  font: {
                    size: 12
                  }
                }
              },
              x: {
                title: {
                  display: true,
                  text: 'Años',
                  font: {
                    size: 14,
                    weight: 'bold'
                  }
                },
                ticks: {
                  font: {
                    size: 12
                  }
                }
              }
            },
            interaction: {
              intersect: false,
              mode: 'index'
            },
            animation: {
              duration: 1000,
              easing: 'easeInOutQuart'
            }
          }
        })
      }
    }

    // Renderizar gráfico cuando el componente se monte
    onMounted(() => {
      nextTick(() => {
        renderChart()
      })
    })

    // Observar cambios en los datos y actualizar el gráfico
    watch(() => props.chartData, () => {
      nextTick(() => {
        renderChart()
      })
    }, { deep: true })

    return {
      chartCanvas
    }
  }
}
</script>

<style scoped>
.chart-container {
  position: relative;
  height: 400px;
  width: 100%;
  margin: 0 auto;
}

/* Responsive */
@media (max-width: 768px) {
  .chart-container {
    height: 300px;
  }
}

@media (max-width: 480px) {
  .chart-container {
    height: 250px;
  }
}
</style>