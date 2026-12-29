<template>
  <div class="app-shell" :class="{ 'active-shell': step === 'exam' }">
    <header class="topbar">
      <div class="brand">
        <img class="brand-logo" src="/assessment-logo.png" alt="Assessment logo" width="217" height="148" />
        <div class="brand-name">Technical Aptitude Assessment</div>
      </div>
      <div v-if="step === 'exam'" class="exam-header">
        <div class="candidate-line">{{ candidateName }}</div>
        <div class="clock" :class="{ urgent: remaining <= 300 }" role="timer" aria-live="off"><TimeRing :fraction="remaining / DURATION" :urgent="remaining <= 300" /><div class="clock-readout"><small>Time remaining</small><span>{{ formatTime(remaining) }}</span></div></div>
      </div>
    </header>

    <main v-if="step === 'registration'" class="registration-layout">
      <div class="registration-card">
        <aside class="overview-panel" aria-labelledby="overview-title">
          <h2 id="overview-title">Assessment overview</h2>
          <dl class="assessment-meta">
            <div><dd>60</dd><dt>Questions</dt></div>
            <div><dd>120</dd><dt>Minutes</dt></div>
          </dl>
          <div class="section-summary">
            <div><span>English Grammar</span><strong>10</strong></div>
            <div><span>Aptitude</span><strong>20</strong></div>
            <div><span>Technical</span><strong>30</strong></div>
          </div>
        </aside>
        <section class="registration-form-panel">
          <h1>Candidate details</h1>
        <form class="candidate-form" @submit.prevent="submitDetails">
          <label class="field">Full name <span>*</span><input v-model.trim="details.name" autocomplete="name" placeholder="Enter your full name" maxlength="100" required /></label>
          <label class="field">Mobile number <span>*</span><input v-model.trim="details.mobile" autocomplete="tel" inputmode="tel" type="tel" placeholder="Mobile number" required maxlength="18" /></label>
          <label class="field">Gender <span>*</span><select v-model="details.gender" required><option value="" disabled>Select gender</option><option>Female</option><option>Male</option><option>Non-binary</option><option>Prefer not to say</option><option>Other</option></select></label>
          <label class="field">Registered email ID <span>*</span><input v-model.trim="details.email" autocomplete="email" type="email" placeholder="name@example.com" maxlength="254" required /></label>
          <label class="field">College name <span>*</span><input v-model.trim="details.college" autocomplete="organization" placeholder="Enter your college name" maxlength="160" required /></label>
          <label class="field">Date of birth <span>*</span><input v-model="details.dob" type="date" autocomplete="bday" min="1900-01-01" :max="todayISO" required /></label>
          <label class="consent full"><input v-model="consented" type="checkbox" required /><span>I agree to camera and microphone access. </span></label>
          <div v-if="formError" class="notice error full" role="alert">{{ formError }}</div>
          <div class="form-actions full"><button type="submit" class="primary">Continue <span aria-hidden="true">→</span></button></div>
        </form>
        </section>
      </div>
    </main>

    <main v-else-if="step === 'permissions'" class="setup-layout">
      <section class="setup-card">
        <h1>Camera &amp; microphone setup</h1>
        <p class="muted">Enable both devices to start the assessment.</p>
        <div class="setup-panel">
          <div class="device-preview large-preview">
            <video v-show="cameraReady" ref="setupVideo" autoplay muted playsinline aria-label="Local camera preview"></video>
            <div v-if="!cameraReady" class="camera-placeholder">Camera off</div>
            <div class="preview-tag" v-if="cameraReady"><span class="status-dot"></span></div>
          </div>
          <div class="device-list">
            <div class="device-item"><span>Camera</span><span class="device-status" :class="{ready:cameraReady}">{{ cameraReady ? 'On' : 'Off' }}</span></div>
            <div class="device-item"><span>Microphone</span><span class="device-status" :class="{ready:micReady}">{{ micReady ? 'On' : 'Off' }}</span></div>
            <p class="muted">Fullscreen begins when you start. Keep this page open; refreshing clears your session.</p>
          </div>
        </div>
        <div v-if="deviceError" class="notice error" role="alert">{{ deviceError }}</div>
        <div class="setup-actions">
          <button class="secondary" type="button" @click="backToDetails">Back</button>
          <button v-if="!devicesReady" class="primary" type="button" :disabled="mediaPending" @click="enableDevices">{{ mediaPending ? 'Waiting for browser permission…' : 'Enable camera & microphone' }}</button>
          <button v-else class="primary" type="button" :disabled="starting" @click="startExam">{{ starting ? 'Starting…' : 'Start assessment · 120 minutes' }} <span aria-hidden="true">→</span></button>
        </div>
      </section>
    </main>

    <main v-else-if="step === 'exam'" class="exam-layout">
      <div v-if="!fullscreenActive || !devicesReady" class="notice warning exam-warning" role="status">
        <span v-if="!fullscreenActive">Fullscreen was exited. Return to fullscreen to continue the intended session.</span>
        <span v-if="!devicesReady"> A device is disconnected or unavailable. Reconnect when ready.</span>
        <div class="warning-actions"><button v-if="!fullscreenActive" class="small-button" @click="restoreFullscreen">Return to fullscreen</button><button v-if="!devicesReady" class="small-button" @click="enableDevices" :disabled="mediaPending">{{ mediaPending ? 'Connecting…' : 'Reconnect devices' }}</button></div>
      </div>
      <div v-if="deviceError" class="notice error exam-warning" role="alert">{{ deviceError }}</div>
      <section class="question-area">
        <div class="section-tabs" aria-label="Exam sections">
          <button v-for="section in sections" :key="section.name" :class="{ selected: question.section === section.name }" :aria-pressed="question.section === section.name" @click="goTo(section.start)">
            <span>{{ section.name }}</span><small>{{ sectionAnswered(section) }}/{{ section.end - section.start + 1 }}</small>
          </button>
        </div>
        <article class="question-card">
          <div class="question-header">
            <h2>Question {{ question.id }} <span>of 60</span></h2>
            <button class="flag-button" :class="{flagged: flags[current]}" @click="toggleFlag" :aria-pressed="!!flags[current]"><span aria-hidden="true">⚑</span> {{ flags[current] ? 'Marked' : 'Mark for review' }}</button>
          </div>
          <div class="question-prompt">{{ question.prompt }}</div>
          <div class="option-list" role="radiogroup" :aria-label="'Answers for question '+question.id">
            <label v-for="(option,i) in question.options" :key="question.id+'-'+i" class="option" :class="{ chosen: answers[current] === i }">
              <input type="radio" :name="'question-'+question.id" :value="i" :checked="answers[current] === i" @change="choose(i)" />
              <span class="option-letter">{{ letters[i] }}</span><span class="option-text">{{ option }}</span><span class="option-indicator" aria-hidden="true"></span>
            </label>
          </div>
          <button class="text-button" type="button" :disabled="answers[current] === null" @click="clearAnswer">Clear response</button>
          <div class="question-footer">
            <button type="button" class="secondary" @click="goTo(current-1)" :disabled="current===0">← Previous</button>
            
            <button v-if="current < 59" type="button" class="primary" @click="goTo(current+1)">Save &amp; next →</button>
            <button v-else type="button" class="primary" @click="showSubmit=true">Finish assessment</button>
          </div>
        </article>
      </section>
      <aside class="exam-sidebar">
        <section class="side-card">
          <div class="side-heading"><h3>Question navigator</h3><span>{{ answeredCount }}/60</span></div>
          <div class="progress" role="progressbar" :aria-valuenow="answeredCount" aria-valuemin="0" aria-valuemax="60" aria-label="Questions answered"><div :style="{width: (answeredCount/60*100)+'%'}"></div></div>
          <div class="summary-counts"><span><i class="legend answered"></i>{{ answeredCount }} answered</span><span><i class="legend unvisited"></i>{{ 60-answeredCount }} unanswered</span><span><i class="legend marked"></i>{{ flagCount }} marked</span></div>
          <div v-for="section in sections" :key="section.name" class="navigator-group">
            <h4>{{ section.name }}</h4>
            <div class="question-grid">
              <button v-for="num in range(section.start,section.end)" :key="num" type="button" :class="{ 'answered-cell': answers[num]!==null, 'flag-cell': flags[num], 'current-cell': current===num }" :aria-current="current===num ? 'step' : undefined" :aria-label="'Question '+(num+1)+(answers[num]!==null?', answered':', unanswered')+(flags[num]?', marked for review':'')" @click="goTo(num)">{{ num+1 }}</button>
            </div>
          </div>
          <button class="primary submit-button" type="button" @click="showSubmit=true">Submit assessment</button>
        </section>
        <section class="side-card monitor-card">
          <div class="side-heading"><h3>Device status</h3><span v-if="devicesReady" class="live-label"><span class="status-dot"></span>Live</span><span v-else class="offline-label">Attention</span></div>
          <div class="device-preview small-preview"><video v-show="cameraReady" ref="examVideo" autoplay muted playsinline aria-label="Local camera preview"></video><div v-if="!cameraReady" class="camera-placeholder"><p>Camera unavailable</p></div><div class="preview-tag" v-if="cameraReady"></div></div>
          <div class="monitor-status"><span :class="{on:cameraReady}"><i></i> Camera {{ cameraReady ? 'on' : 'off' }}</span><span :class="{on:micReady}"><i></i> Mic {{ micReady ? 'on' : 'off' }}</span></div>
        </section>
      </aside>
    </main>

    <main v-else class="completion-layout">
      <section class="completion-card" role="status" aria-live="polite">
        <div class="completion-icon" aria-hidden="true">✓</div>
        <h1>Assessment completed</h1>
        <p>{{ autoSubmitted ? 'Your time has elapsed. The session has ended.' : 'Thank you for your time.' }}</p>
        <button class="primary" @click="reset">Return to start</button>
      </section>
    </main>

    <div v-if="showSubmit && step==='exam'" class="modal-backdrop" @click.self="showSubmit=false">
      <section class="modal" role="dialog" aria-modal="true" aria-labelledby="submit-title">
        <h2 id="submit-title">Submit assessment?</h2>
        <p>You have answered <strong>{{ answeredCount }} of 60</strong> questions.</p>
        <div v-if="answeredCount<60" class="notice warning">{{ 60-answeredCount }} unanswered question{{ 60-answeredCount===1?'':'s' }} will remain unanswered.</div>
        <p class="muted">You will not be able to change your answers after submitting.</p>
        <div class="modal-actions"><button class="secondary" @click="showSubmit=false">Continue assessment</button><button class="primary" @click="finish(false)">Confirm submission</button></div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import TimeRing from './components/TimeRing.vue'
import questions from './questions.json'

const DURATION = 120 * 60
const sections = [{ name:'English Grammar', start:0, end:9 }, { name:'Aptitude', start:10, end:29 }, { name:'Technical', start:30, end:59 }]
const letters = ['A','B','C','D']
const emptyDetails = () => ({name:'',mobile:'',email:'',college:'',gender:'',dob:''})
const details = reactive(emptyDetails())
const today = new Date()
const todayISO = [today.getFullYear(),String(today.getMonth()+1).padStart(2,'0'),String(today.getDate()).padStart(2,'0')].join('-')
const step = ref('registration'), consented=ref(false), formError=ref('')
const deviceError=ref(''), mediaPending=ref(false), starting=ref(false)
const cameraReady=ref(false), micReady=ref(false)
const devicesReady=computed(()=>cameraReady.value && micReady.value)
const fullscreenActive=ref(false)
const setupVideo=ref(null), examVideo=ref(null)
const current=ref(0), answers=ref(Array(60).fill(null)), flags=ref(Array(60).fill(false))
const remaining=ref(DURATION), showSubmit=ref(false), autoSubmitted=ref(false)
const candidateName=computed(()=>details.name.trim())
const question=computed(()=>questions[current.value])
const answeredCount=computed(()=>answers.value.filter(a=>a!==null).length)
const flagCount=computed(()=>flags.value.filter(Boolean).length)
let stream=null, timerId=null, deadline=0, mediaRequest=0
const range=(a,b)=>Array.from({length:b-a+1},(_,i)=>i+a)
const sectionAnswered=s=>answers.value.slice(s.start,s.end+1).filter(a=>a!==null).length

function submitDetails(){
  formError.value=''
  const digits=details.mobile.replace(/\D/g,'')
  if (!details.name.trim() || !details.college.trim()) { formError.value='Please enter your full name and college name.'; return }
  if (!/^\+?[\d\s()-]+$/.test(details.mobile) || digits.length<10 || digits.length>15) {formError.value='Enter a valid mobile number containing 10–15 digits.';return}
  if (!details.dob || details.dob<'1900-01-01'||details.dob>todayISO){formError.value='Enter a valid date of birth.';return}
  if(!consented.value){formError.value='Please confirm consent to continue.';return}
  step.value='permissions'
  window.scrollTo({top:0})
}

function updateDevices(){
  const active=t=>t.readyState==='live' && t.enabled && !t.muted
  cameraReady.value=!!stream?.getVideoTracks().some(active)
  micReady.value=!!stream?.getAudioTracks().some(active)
}
function attachPreview(){
  const element=step.value==='exam'?examVideo.value:setupVideo.value
  if(element && element.srcObject!==stream){
    element.srcObject=stream
    if(stream) element.play().catch(()=>{})
  }
}
function releaseTracks(){
  if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}
  if(setupVideo.value)setupVideo.value.srcObject=null
  if(examVideo.value)examVideo.value.srcObject=null
  cameraReady.value=false
  micReady.value=false
}
function stopDevices(){
  mediaRequest++
  mediaPending.value=false
  releaseTracks()
}
async function enableDevices(){
  if(mediaPending.value)return
  deviceError.value=''
  if(!window.isSecureContext || !navigator.mediaDevices?.getUserMedia) {
    deviceError.value='Camera and microphone access requires HTTPS or localhost in a supported browser.';return
  }
  const request=++mediaRequest
  mediaPending.value=true
  releaseTracks()
  try {
    const obtained=await navigator.mediaDevices.getUserMedia({video:{width:{ideal:640},height:{ideal:480},facingMode:'user'},audio:true})
    if(request!==mediaRequest || !['permissions','exam'].includes(step.value)){obtained.getTracks().forEach(t=>t.stop());return}
    stream=obtained
    stream.getTracks().forEach(track=>{
      track.addEventListener('ended', updateDevices)
      track.addEventListener('mute', updateDevices)
      track.addEventListener('unmute', updateDevices)
    })
    updateDevices()
    await nextTick()
    attachPreview()
    if(!devicesReady.value)deviceError.value='Both camera and microphone must be available. Reconnect and try again.'
  } catch(e){
    if(request!==mediaRequest)return
    if(e.name==='NotAllowedError'||e.name==='SecurityError')deviceError.value='Permission was not granted. Open the browser site settings, allow camera and microphone, and try again.'
    else if(e.name==='NotFoundError')deviceError.value='A camera or microphone was not found. Connect both devices and try again.'
    else if(e.name==='NotReadableError')deviceError.value='A device is busy or unavailable. Close other applications using it and try again.'
    else deviceError.value='Unable to connect devices. Check your browser permissions and hardware, then try again.'
  }finally{if(request===mediaRequest)mediaPending.value=false}
}

function syncFullscreen(){fullscreenActive.value=!!(document.fullscreenElement||document.webkitFullscreenElement)}
async function requestFull(){
  const el=document.documentElement
  if(document.fullscreenElement||document.webkitFullscreenElement){syncFullscreen();return true}
  if(!el.requestFullscreen&&!el.webkitRequestFullscreen){deviceError.value='Fullscreen is not supported on this browser. Please use an up-to-date desktop browser.';return false}
  try{
    if(el.requestFullscreen)await el.requestFullscreen()
    else {el.webkitRequestFullscreen(); await new Promise(r=>setTimeout(r,250))}
    syncFullscreen()
    if(!fullscreenActive.value){deviceError.value='Fullscreen did not open. Please try again.';return false}
    return true
  }catch(e){deviceError.value='Fullscreen could not open. Please use a supported browser and click Start again.';return false}
}
async function restoreFullscreen(){deviceError.value='';await requestFull()}
function leaveFullscreen(){
  try{if(document.fullscreenElement)document.exitFullscreen().catch(()=>{});else if(document.webkitFullscreenElement)document.webkitExitFullscreen?.()}catch{}
}
async function startExam(){
  if(starting.value||step.value!=='permissions')return
  updateDevices()
  if(!devicesReady.value){deviceError.value='Camera and microphone must both be enabled first.';return}
  starting.value=true
  deviceError.value=''
  try{
    if(!await requestFull())return
    if(step.value!=='permissions'||!devicesReady.value){leaveFullscreen();return}
    remaining.value=DURATION
    deadline=Date.now()+DURATION*1000
    current.value=0
    step.value='exam'
    timerId=setInterval(tick,250)
    await nextTick()
    attachPreview()
    window.scrollTo({top:0})
  }finally{starting.value=false}
}
function tick(){
  if(step.value!=='exam')return
  remaining.value=Math.max(0,Math.ceil((deadline-Date.now())/1000))
  if(remaining.value<=0)finish(true)
}
function formatTime(secs){return [Math.floor(secs/3600),Math.floor((secs%3600)/60),secs%60].map(n=>String(n).padStart(2,'0')).join(':')}
function goTo(index){if(step.value!=='exam'||index<0||index>=questions.length)return;current.value=index}
function choose(index){if(step.value==='exam'&&index>=0&&index<4)answers.value[current.value]=index}
function clearAnswer(){answers.value[current.value]=null}
function toggleFlag(){flags.value[current.value]=!flags.value[current.value]}
function backToDetails(){stopDevices();deviceError.value='';step.value='registration';window.scrollTo({top:0})}
function finish(automatic){
  if(step.value!=='exam')return
  clearInterval(timerId);timerId=null
  autoSubmitted.value=automatic
  showSubmit.value=false
  stopDevices()
  deviceError.value=''
  step.value='completed'
  leaveFullscreen()
  Object.assign(details,emptyDetails())
  answers.value=Array(60).fill(null)
  flags.value=Array(60).fill(false)
  consented.value=false
  window.scrollTo({top:0})
}
function reset(){
  stopDevices();clearInterval(timerId);timerId=null;deadline=0
  Object.assign(details,emptyDetails());consented.value=false;formError.value='';deviceError.value=''
  answers.value=Array(60).fill(null);flags.value=Array(60).fill(false)
  current.value=0;remaining.value=DURATION;autoSubmitted.value=false
  showSubmit.value=false;step.value='registration';window.scrollTo({top:0})
}
function pageHide(){stopDevices();clearInterval(timerId);timerId=null}
function pageShow(e){if(e.persisted && step.value!=='registration'){leaveFullscreen();reset()}}
function visibilityChanged(){if(!document.hidden){tick();updateDevices();syncFullscreen()}}
function beforeUnload(e){if(step.value==='exam'){e.preventDefault();e.returnValue=''}}
function escapeModal(e){if(e.key==='Escape'&&showSubmit.value)showSubmit.value=false}
watch(step,async()=>{await nextTick();attachPreview()})
onMounted(()=>{
  document.addEventListener('fullscreenchange',syncFullscreen)
  document.addEventListener('webkitfullscreenchange',syncFullscreen)
  document.addEventListener('visibilitychange',visibilityChanged)
  document.addEventListener('keydown',escapeModal)
  window.addEventListener('beforeunload',beforeUnload)
  window.addEventListener('pagehide',pageHide)
  window.addEventListener('pageshow',pageShow)
})
onBeforeUnmount(()=>{
  clearInterval(timerId);stopDevices()
  document.removeEventListener('fullscreenchange',syncFullscreen)
  document.removeEventListener('webkitfullscreenchange',syncFullscreen)
  document.removeEventListener('visibilitychange',visibilityChanged)
  document.removeEventListener('keydown',escapeModal)
  window.removeEventListener('beforeunload',beforeUnload)
  window.removeEventListener('pagehide',pageHide)
  window.removeEventListener('pageshow',pageShow)
})
</script>
