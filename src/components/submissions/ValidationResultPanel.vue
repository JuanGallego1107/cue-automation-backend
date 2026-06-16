<template>
  <div class="result-panel">
    <!-- 1. Carga / Estado Pendiente o Procesando -->
    <div v-if="isLoadingOrPending" class="empty-or-loading">
      <div class="skeleton-card">
        <div class="pulse-ring"></div>
        <h4 class="loading-title">Analizando documento...</h4>
        <p class="loading-desc">La Inteligencia Artificial está validando el contenido del archivo. Esto puede tardar hasta un minuto.</p>
        
        <!-- Skeleton bars -->
        <div class="skeleton-bars">
          <div class="skeleton-bar w-3/4"></div>
          <div class="skeleton-bar w-full"></div>
          <div class="skeleton-bar w-5/6"></div>
        </div>
      </div>
    </div>

    <!-- 2. No Hay Resultados (y no está cargando) -->
    <div v-else-if="!hasResult" class="empty-or-loading">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.5"
        class="empty-icon"
      >
        <circle cx="12" cy="12" r="10" />
        <line x1="12" y1="8" x2="12" y2="12" />
        <line x1="12" y1="16" x2="12.01" y2="16" />
      </svg>
      <h4>Análisis no disponible</h4>
      <p>El análisis automático no se ejecutó o el envío falló.</p>
    </div>

    <!-- 3. Resultados Disponibles -->
    <div v-else class="result-content">
      <!-- Encabezado de Resultados -->
      <div class="result-header-card">
        <!-- Score Circular Indicator -->
        <div class="score-section">
          <svg class="score-circle" viewBox="0 0 36 36">
            <path
              class="circle-bg"
              d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"
            />
            <path
              class="circle"
              :stroke-dasharray="`${scorePercent}, 100`"
              :stroke="scoreColor"
              d="M18 2.0845 a 15.9155 15.9155 0 0 1 0 31.831 a 15.9155 15.9155 0 0 1 0 -31.831"
            />
            <text x="18" y="20.35" class="percentage" :fill="scoreColor">{{ scorePercent }}%</text>
          </svg>
          <span class="score-label">Puntaje de Validación</span>
        </div>

        <!-- General Status Info -->
        <div class="status-summary">
          <div class="outcome-badge" :style="{ backgroundColor: outcomeBg, color: outcomeColor }">
            <svg
              v-if="passed"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2.5"
              class="outcome-icon"
            >
              <polyline points="20 6 9 17 4 12" />
            </svg>
            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2.5"
              class="outcome-icon"
            >
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
            <span>{{ passed ? 'Validación Exitosa' : 'Validación con Errores' }}</span>
          </div>
          <p class="summary-text">{{ analysisSummary }}</p>
        </div>
      </div>

      <!-- Sección: Verificaciones (Checks Performados) -->
      <div class="result-section">
        <h4 class="section-title">Chequeos de Cumplimiento</h4>
        <div class="checks-grid">
          <!-- Passed Checks -->
          <div
            v-for="(check, idx) in checksPassed"
            :key="`pass-${idx}`"
            class="check-item passed"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="3"
              class="check-icon"
            >
              <polyline points="20 6 9 17 4 12" />
            </svg>
            <span>{{ check }}</span>
          </div>

          <!-- Failed Checks -->
          <div
            v-for="(check, idx) in checksFailed"
            :key="`fail-${idx}`"
            class="check-item failed"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="3"
              class="check-icon"
            >
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
            <span>{{ check }}</span>
          </div>
        </div>
      </div>

      <!-- Sección: Observaciones Encontradas (Issues) -->
      <div v-if="hasIssues" class="result-section">
        <h4 class="section-title">Observaciones Encontradas</h4>
        
        <div class="issues-list">
          <!-- Critical Issues -->
          <div v-if="groupedIssues.critico.length > 0" class="severity-group critico">
            <div class="severity-header">
              <span class="severity-badge critico">Crítico</span>
              <span class="count-text">{{ groupedIssues.critico.length }} issue(s)</span>
            </div>
            <div class="issues-grid">
              <div v-for="(issue, idx) in groupedIssues.critico" :key="`crit-${idx}`" class="issue-card">
                <div class="issue-meta">
                  <span class="field-tag">Campo: {{ issue.field || 'General' }}</span>
                </div>
                <p class="issue-desc">{{ issue.description }}</p>
                <div class="issue-rec">
                  <strong>Recomendación:</strong> {{ issue.recommendation }}
                </div>
              </div>
            </div>
          </div>

          <!-- Warning Issues -->
          <div v-if="groupedIssues.advertencia.length > 0" class="severity-group advertencia">
            <div class="severity-header">
              <span class="severity-badge advertencia">Advertencia</span>
              <span class="count-text">{{ groupedIssues.advertencia.length }} issue(s)</span>
            </div>
            <div class="issues-grid">
              <div v-for="(issue, idx) in groupedIssues.advertencia" :key="`warn-${idx}`" class="issue-card">
                <div class="issue-meta">
                  <span class="field-tag">Campo: {{ issue.field || 'General' }}</span>
                </div>
                <p class="issue-desc">{{ issue.description }}</p>
                <div class="issue-rec">
                  <strong>Recomendación:</strong> {{ issue.recommendation }}
                </div>
              </div>
            </div>
          </div>

          <!-- Informational Issues -->
          <div v-if="groupedIssues.informativo.length > 0" class="severity-group informativo">
            <div class="severity-header">
              <span class="severity-badge informativo">Informativo</span>
              <span class="count-text">{{ groupedIssues.informativo.length }} issue(s)</span>
            </div>
            <div class="issues-grid">
              <div v-for="(issue, idx) in groupedIssues.informativo" :key="`info-${idx}`" class="issue-card">
                <div class="issue-meta">
                  <span class="field-tag">Campo: {{ issue.field || 'General' }}</span>
                </div>
                <p class="issue-desc">{{ issue.description }}</p>
                <div class="issue-rec">
                  <strong>Recomendación:</strong> {{ issue.recommendation }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Sección: Cobertura de Plan de Estudios (Currículo) -->
      <div v-if="hasCurriculumCompliance" class="result-section curriculum-compliance-section">
        <div class="compliance-header-row">
          <h4 class="section-title text-indigo">Análisis de Cobertura del Currículo</h4>
          
          <div v-if="submission.subject?.curriculum" class="subject-curriculum-info">
            <span class="info-label">Plan de Estudios (Referencia):</span>
            <a :href="getCurriculumUrl(submission.subject.curriculum.url)" target="_blank" class="curr-download-link" title="Descargar currículo de referencia">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="curr-download-icon">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                <polyline points="14 2 14 8 20 8"/>
              </svg>
              <span>{{ submission.subject.curriculum.original_filename }}</span>
            </a>
          </div>
        </div>
        
        <!-- Porcentaje de Cobertura -->
        <div v-if="curriculumCompliance.coverage_percentage !== undefined" class="coverage-overview">
          <div class="coverage-bar-container">
            <span class="coverage-label">Porcentaje de Cobertura Temática:</span>
            <div class="progress-bar-wrapper">
              <div class="progress-bar" :style="{ width: `${curriculumCompliance.coverage_percentage}%`, backgroundColor: getCoverageColor(curriculumCompliance.coverage_percentage) }"></div>
            </div>
            <span class="coverage-value" :style="{ color: getCoverageColor(curriculumCompliance.coverage_percentage) }">{{ curriculumCompliance.coverage_percentage }}%</span>
          </div>
        </div>

        <!-- Observaciones -->
        <div v-if="curriculumCompliance.observations" class="compliance-observations">
          <h5>Observaciones de Contenido</h5>
          <p class="compliance-text">{{ curriculumCompliance.observations }}</p>
        </div>

        <!-- Temas del Currículo y Cobertura -->
        <div class="topics-grid" v-if="curriculumCompliance.curriculum_topics?.length || curriculumCompliance.missing_topics?.length || curriculumCompliance.covered_topics?.length">
          <!-- Temas Faltantes -->
          <div v-if="curriculumCompliance.missing_topics?.length" class="topics-column missing">
            <h5>Temas Faltantes ({{ curriculumCompliance.missing_topics.length }})</h5>
            <ul>
              <li v-for="(topic, idx) in curriculumCompliance.missing_topics" :key="`missing-${idx}`">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" class="topic-icon-missing">
                  <line x1="18" y1="6" x2="6" y2="18"></line>
                  <line x1="6" y1="6" x2="18" y2="18"></line>
                </svg>
                <span>{{ topic }}</span>
              </li>
            </ul>
          </div>

          <!-- Temas Cubiertos -->
          <div v-if="curriculumCompliance.covered_topics?.length" class="topics-column covered">
            <h5>Temas Cubiertos ({{ curriculumCompliance.covered_topics.length }})</h5>
            <ul>
              <li v-for="(topic, idx) in curriculumCompliance.covered_topics" :key="`covered-${idx}`">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" class="topic-icon-covered">
                  <polyline points="20 6 9 17 4 12"></polyline>
                </svg>
                <span>{{ topic }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Sección: Recomendaciones para el Docente -->
      <div v-if="hasIssues && recommendations" class="result-section recommendations-section">
        <h4 class="section-title text-purple">Recomendaciones para el Docente</h4>
        <p class="recommendations-text">{{ recommendations }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { SUBMISSION_STATUS } from '@/constants/submissionStatuses'

const props = defineProps({
  submission: {
    type: Object,
    required: true,
  },
})

// Determina si está en proceso o pendiente, lo que significa que el análisis de IA está ejecutándose
const isLoadingOrPending = computed(() => {
  return (
    props.submission.status === SUBMISSION_STATUS.PENDING ||
    props.submission.status === SUBMISSION_STATUS.PROCESSING
  )
})

// Determina si hay algún resultado cargado
const hasResult = computed(() => {
  return !!(props.submission.validation_result || props.submission.ai_analysis)
})

const valResult = computed(() => props.submission.validation_result || {})
const aiAnalysis = computed(() => props.submission.ai_analysis || {})

// Campos derivados
const passed = computed(() => {
  if (valResult.value.id !== undefined) return !!valResult.value.passed
  return aiAnalysis.value.result === 'pass'
})

const scorePercent = computed(() => {
  const s = valResult.value.score ?? aiAnalysis.value.confidence_score
  if (s === null || s === undefined) return 0
  // Convertir decimal [0, 1] a porcentaje si es flotante menor a 2, o usar directo
  return s <= 1 && s > 0 ? Math.round(s * 100) : Math.round(Number(s))
})

const scoreColor = computed(() => {
  const s = scorePercent.value
  if (s >= 90) return '#3A6200'
  if (s >= 70) return '#7A4200'
  return '#CF636B'
})

const outcomeColor = computed(() => (passed.value ? '#3A6200' : '#CF636B'))
const outcomeBg = computed(() => (passed.value ? 'rgba(213, 237, 171, 0.4)' : 'rgba(207, 99, 107, 0.1)'))

const analysisSummary = computed(() => {
  return aiAnalysis.value.summary || 'Resumen de validación no estructurado por el servidor.'
})

const checksPassed = computed(() => {
  return valResult.value.checks_passed || []
})

const checksFailed = computed(() => {
  return valResult.value.checks_failed || []
})

const recommendations = computed(() => {
  return valResult.value.recommendations || aiAnalysis.value.recommendations || ''
})

// Issues del análisis IA
const hasIssues = computed(() => {
  return (aiAnalysis.value.findings?.length || 0) > 0
})

const groupedIssues = computed(() => {
  const findings = aiAnalysis.value.findings || []
  const groups = {
    critico: [],
    advertencia: [],
    informativo: [],
  }

  findings.forEach((issue) => {
    // Normalizar severidad
    let severity = (issue.severity || 'informativo').toLowerCase()
    
    // Mapear variantes de acentos
    if (severity === 'crítico' || severity === 'critico') severity = 'critico'
    else if (severity === 'advertencia' || severity === 'warning') severity = 'advertencia'
    else severity = 'informativo'

    if (groups[severity]) {
      groups[severity].push(issue)
    } else {
      groups.informativo.push(issue)
    }
  })

  return groups
})

const curriculumCompliance = computed(() => aiAnalysis.value.curriculum_compliance || {})

const hasCurriculumCompliance = computed(() => {
  const cc = aiAnalysis.value.curriculum_compliance
  if (!cc) return false
  return !!(
    cc.observations ||
    cc.coverage_percentage !== undefined ||
    cc.curriculum_topics?.length ||
    cc.covered_topics?.length ||
    cc.missing_topics?.length
  )
})

function getCoverageColor(percentage) {
  if (percentage >= 90) return '#3A6200'
  if (percentage >= 70) return '#7A4200'
  return '#CF636B'
}

function getCurriculumUrl(urlPath) {
  if (!urlPath) return '#'
  if (urlPath.startsWith('http')) return urlPath
  const baseUrl = import.meta.env.VITE_API_URL || 'http://localhost:8000'
  return `${baseUrl}${urlPath}`
}
</script>

<style scoped>
.result-panel {
  width: 100%;
}

.empty-or-loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 4rem 2rem;
  background: var(--c-surface);
  border: 1px solid var(--c-border);
  border-radius: 16px;
  color: var(--c-text-muted);
  min-height: 380px;
}

.empty-icon {
  width: 48px;
  height: 48px;
  color: var(--c-text-faint);
  margin-bottom: 1.25rem;
}

.empty-or-loading h4 {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--c-text);
  margin-bottom: 0.5rem;
}

.empty-or-loading p {
  font-size: 0.85rem;
  max-width: 320px;
  line-height: 1.5;
  margin: 0;
}

/* Skeleton Loading styles */
.skeleton-card {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.pulse-ring {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 3px solid var(--c-primary-mid);
  border-top-color: var(--c-primary);
  animation: spin 1s linear infinite;
  margin-bottom: 1.5rem;
}

.loading-title {
  color: var(--c-text);
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.loading-desc {
  color: var(--c-text-muted) !important;
  font-size: 0.85rem;
  max-width: 380px !important;
  margin-bottom: 2rem !important;
}

.skeleton-bars {
  width: 100%;
  max-width: 360px;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  align-items: center;
}

.skeleton-bar {
  height: 10px;
  background: #e2e8f0;
  border-radius: 5px;
  animation: pulse 1.5s ease-in-out infinite;
}

.w-3\/4 { width: 75%; }
.w-full { width: 100%; }
.w-5\/6 { width: 83.333%; }

@keyframes pulse {
  0%, 100% {
    opacity: 0.4;
  }
  50% {
    opacity: 0.85;
  }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Result Content */
.result-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

/* Header Card (Circular chart + Summary) */
.result-header-card {
  background: var(--c-surface);
  border: 1px solid var(--c-border);
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 2rem;
}

@media (max-width: 640px) {
  .result-header-card {
    flex-direction: column;
    text-align: center;
    gap: 1.5rem;
  }
}

.score-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  flex-shrink: 0;
}

.score-circle {
  width: 100px;
  height: 100px;
}

.circle-bg {
  fill: none;
  stroke: var(--c-border);
  stroke-width: 3;
}

.circle {
  fill: none;
  stroke-width: 3;
  stroke-linecap: round;
  transform: rotate(-90deg);
  transform-origin: 50% 50%;
  transition: stroke-dasharray 0.5s ease;
}

.percentage {
  font-family: 'Inter', sans-serif;
  font-size: 8.5px;
  font-weight: 800;
  text-anchor: middle;
}

.score-label {
  font-size: 0.725rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--c-text-muted);
  font-weight: 600;
}

.status-summary {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.75rem;
  flex: 1;
}

@media (max-width: 640px) {
  .status-summary {
    align-items: center;
  }
}

.outcome-badge {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.825rem;
  font-weight: 700;
  border: 1px solid var(--c-border);
}

.outcome-icon {
  width: 14px;
  height: 14px;
}

.summary-text {
  font-size: 0.875rem;
  line-height: 1.5;
  color: var(--c-text-muted);
  margin: 0;
}

/* Sections */
.result-section {
  background: var(--c-surface);
  border: 1px solid var(--c-border);
  border-radius: 16px;
  padding: 1.25rem 1.5rem;
}

.section-title {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--c-text);
  margin-bottom: 1rem;
}

/* Compliance Checks grid */
.checks-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 0.75rem;
}

.check-item {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  padding: 0.75rem 1rem;
  border-radius: 12px;
  font-size: 0.825rem;
  line-height: 1.4;
  border: 1px solid;
}

.check-item.passed {
  background: rgba(213, 237, 171, 0.2);
  border-color: rgba(58, 98, 0, 0.15);
  color: var(--c-text);
}

.check-item.passed .check-icon {
  color: var(--c-success-text);
}

.check-item.failed {
  background: var(--c-danger-pale);
  border-color: rgba(207, 99, 107, 0.2);
  color: var(--c-text);
}

.check-item.failed .check-icon {
  color: var(--c-danger);
}

.check-icon {
  width: 14px;
  height: 14px;
  margin-top: 2px;
  flex-shrink: 0;
}

/* Issues Severity groupings */
.issues-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.severity-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1rem;
  border-radius: 12px;
  border: 1px solid;
}

.severity-group.critico {
  background: var(--c-danger-pale);
  border-color: rgba(207, 99, 107, 0.2);
}

.severity-group.advertencia {
  background: rgba(255, 204, 158, 0.15);
  border-color: rgba(122, 66, 0, 0.15);
}

.severity-group.informativo {
  background: var(--c-primary-pale);
  border-color: var(--c-primary-mid);
}

.severity-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.severity-badge {
  font-size: 0.725rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 0.15rem 0.5rem;
  border-radius: 6px;
}

.severity-badge.critico     { background: var(--c-danger);        color: white; }
.severity-badge.advertencia { background: var(--c-warning);        color: var(--c-warning-text); }
.severity-badge.informativo { background: var(--c-primary);        color: white; }

.count-text {
  font-size: 0.75rem;
  color: var(--c-text-muted);
  font-weight: 600;
}

.issues-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 0.75rem;
}

.issue-card {
  background: var(--c-surface);
  border: 1px solid var(--c-border);
  border-radius: 8px;
  padding: 0.75rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.field-tag {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--c-primary);
}

.issue-desc {
  font-size: 0.825rem;
  line-height: 1.4;
  color: var(--c-text);
  margin: 0;
}

.issue-rec {
  font-size: 0.8rem;
  line-height: 1.4;
  color: var(--c-text-muted);
  margin: 0;
  border-top: 1px dashed var(--c-border);
  padding-top: 0.4rem;
  margin-top: 0.2rem;
}

.issue-rec strong {
  color: var(--c-text);
}

/* Recommendations Section */
.recommendations-section {
  border-color: var(--c-primary-mid);
  background: var(--c-primary-pale);
}

.text-purple {
  color: var(--c-primary) !important;
}

.recommendations-text {
  font-size: 0.85rem;
  line-height: 1.5;
  color: var(--c-text);
  margin: 0;
  white-space: pre-wrap;
}

/* Curriculum Compliance Section */
.curriculum-compliance-section {
  border-color: rgba(99, 102, 241, 0.2);
  background: rgba(99, 102, 241, 0.04);
}

.text-indigo {
  color: #4f46e5 !important;
}

.coverage-overview {
  margin-bottom: 1.25rem;
}

.coverage-bar-container {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.coverage-label {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--c-text-muted);
}

.progress-bar-wrapper {
  flex: 1;
  height: 8px;
  background: var(--c-border);
  border-radius: 4px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  border-radius: 4px;
  transition: width 0.5s ease;
}

.coverage-value {
  font-size: 0.95rem;
  font-weight: 800;
}

.compliance-observations {
  margin-bottom: 1.25rem;
}

.compliance-observations h5,
.topics-column h5 {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--c-text);
  margin: 0 0 0.5rem 0;
}

.compliance-text {
  font-size: 0.85rem;
  line-height: 1.5;
  color: var(--c-text-muted);
  margin: 0;
}

.topics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-top: 1rem;
}

.topics-column {
  background: var(--c-surface);
  border: 1px solid var(--c-border);
  border-radius: 12px;
  padding: 1rem;
}

.topics-column.missing {
  border-color: rgba(207, 99, 107, 0.15);
  background: rgba(207, 99, 107, 0.02);
}

.topics-column.covered {
  border-color: rgba(58, 98, 0, 0.15);
  background: rgba(213, 237, 171, 0.05);
}

.topics-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.topics-column li {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  font-size: 0.8rem;
  line-height: 1.4;
  color: var(--c-text);
}

.topic-icon-missing {
  width: 14px;
  height: 14px;
  color: var(--c-danger);
  flex-shrink: 0;
  margin-top: 2px;
}

.topic-icon-covered {
  width: 14px;
  height: 14px;
  color: var(--c-success-text);
  flex-shrink: 0;
  margin-top: 2px;
}

.compliance-header-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  border-bottom: 1px solid var(--c-border);
  padding-bottom: 0.6rem;
  margin-bottom: 1.25rem;
}

.compliance-header-row .section-title {
  border-bottom: none;
  padding-bottom: 0;
  margin-bottom: 0;
}

.subject-curriculum-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
}

.info-label {
  font-weight: 600;
  color: var(--c-text-muted);
}

.curr-download-link {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  color: var(--c-primary);
  text-decoration: none;
  font-weight: 700;
}

.curr-download-link:hover {
  text-decoration: underline;
}

.curr-download-icon {
  width: 15px;
  height: 15px;
}

@media (max-width: 640px) {
  .result-section {
    padding: 1rem;
    border-radius: 12px;
  }
  .checks-grid {
    grid-template-columns: 1fr;
  }
  .coverage-bar-container {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  .progress-bar-wrapper {
    width: 100%;
  }
  .compliance-header-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  .subject-curriculum-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
}
</style>
