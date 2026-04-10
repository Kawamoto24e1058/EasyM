<script lang="ts">
	import * as Tone from 'tone';
	import { onMount } from 'svelte';

	// State
	let audioStarted = $state(false);
	let isRecording = $state(false);
	let currentBeat = $state(0);
	let currentRhythm = $state<'4n' | '8n' | '16n'>('4n');
	let currentGroove = $state<'straight' | 'swing' | 'trap'>('straight');
	
	// Arranger State
	let isArrangerActive = $state(false);
	let currentSectionName = $state<'A' | 'B'>('A');
	let currentChordName = $state('Am');
	let currentBarCount = $state(0); // 0-31
	let arrangerEventId: number | null = null;

	// Mixing State
	let vocalVolume = $state(0);
	let drumVolume = $state(0);
	let bassVolume = $state(-6);
	let chordVolume = $state(-12);
	let masterVolume = $state(-3);
	
	// FX State
	let isReverbOn = $state(false);
	let isDelayOn = $state(false);

	// Core Audio Objects
	let kickSynth: Tone.MembraneSynth;
	let snareSynth: Tone.NoiseSynth;
	let bassSynth: Tone.MonoSynth;
	let chordSynth: Tone.PolySynth;
	let player: Tone.GrainPlayer | null = null;
	let analyser: Tone.Analyser;
	let repeatEventId: number | null = null;
	let kickRepeatId: number | null = null;
	
	// Routing & Mixing
	let limiter: Tone.Limiter;
	let vocalChannel: Tone.Channel;
	let drumChannel: Tone.Channel;
	let bassChannel: Tone.Channel;
	let chordChannel: Tone.Channel;
	
	// FX Nodes
	let reverb: Tone.Reverb;
	let delay: Tone.FeedbackDelay;
	
	// Visualizer Refs
	let canvas: HTMLCanvasElement | undefined = undefined;
	let ctx: CanvasRenderingContext2D | null = null;
	let animationId: number = 0;

	// Native MediaRecorder Objects
	let mediaRecorder: MediaRecorder | null = null;
	let audioChunks: Blob[] = [];
	let lastSavedBlob: Blob | null = null;

	onMount(() => {
		console.log("[Mount] Component mounted.");
		
		// Setup Master Limiter
		limiter = new Tone.Limiter(-2).toDestination();
		
		// Setup Analyser (connected to limiter for visual readout of final mix)
		analyser = new Tone.Analyser('fft', 256);
		limiter.connect(analyser);

		// Setup Mixer Channels
		vocalChannel = new Tone.Channel(0).connect(limiter);
		drumChannel = new Tone.Channel(0).connect(limiter);
		bassChannel = new Tone.Channel(-6).connect(limiter);
		chordChannel = new Tone.Channel(-12).connect(limiter);

		// Setup Spatial Effects (initial wet: 0)
		reverb = new Tone.Reverb({ decay: 4, wet: 0 });
		delay = new Tone.FeedbackDelay("8n.", 0.4);
		delay.wet.value = 0;

		// Routing: delay -> reverb -> vocalChannel
		delay.connect(reverb);
		reverb.connect(vocalChannel);

		// Kick Drum (4-on-the-floor)
		kickSynth = new Tone.MembraneSynth({
			envelope: { attack: 0.001, decay: 0.4, sustain: 0 }
		});
		kickSynth.connect(drumChannel);

		// Snare Synth (for Section B)
		snareSynth = new Tone.NoiseSynth({
			noise: { type: 'white' },
			envelope: { attack: 0.001, decay: 0.2, sustain: 0 }
		}).connect(drumChannel);

		// Bass Synth (Deep EDM Bass)
		bassSynth = new Tone.MonoSynth({
			oscillator: { type: 'square' },
			envelope: { attack: 0.05, decay: 0.3, sustain: 0.4, release: 0.1 },
			filter: { Q: 1, type: 'lowpass', rolloff: -24 },
			filterEnvelope: { attack: 0.01, decay: 0.2, sustain: 0, release: 0.1, baseFrequency: 100, octaves: 2.5 }
		}).connect(bassChannel);

		// Chord Synth (Super Saw)
		chordSynth = new Tone.PolySynth(Tone.Synth, {
			oscillator: { type: 'sawtooth' },
			envelope: { attack: 0.1, decay: 0.3, sustain: 0.5, release: 0.8 }
		}).connect(chordChannel);
		
		Tone.Transport.bpm.value = 128;

		// Initial Kick Schedule
		updateKickPattern();

		// Canvas Setup
		if (canvas) {
			ctx = canvas.getContext('2d');
			if (ctx) {
				resizeCanvas();
				startVisualizer();
			}
		}

		// Check for Shared Session
		checkSharedSession();

		return () => {
			console.log("[Unmount] Cleaning up.");
			cancelAnimationFrame(animationId);
			Tone.Transport.stop();
			Tone.Transport.cancel();
			if (player) player.dispose();
			if (repeatEventId !== null) Tone.Transport.clear(repeatEventId);
			if (kickRepeatId !== null) Tone.Transport.clear(kickRepeatId);
			if (arrangerEventId !== null) Tone.Transport.clear(arrangerEventId);
			reverb.dispose();
			delay.dispose();
			snareSynth.dispose();
			bassSynth.dispose();
			chordSynth.dispose();
			vocalChannel.dispose();
			drumChannel.dispose();
			bassChannel.dispose();
			chordChannel.dispose();
			limiter.dispose();
		};
	});

	// Reactively update volumes
	$effect(() => { vocalChannel.volume.value = vocalVolume; });
	$effect(() => { drumChannel.volume.value = drumVolume; });
	$effect(() => { bassChannel.volume.value = bassVolume; });
	$effect(() => { chordChannel.volume.value = chordVolume; });
	$effect(() => { Tone.Destination.volume.value = masterVolume; });

	function getActualInterval() {
		if (currentGroove === 'trap') {
			return currentRhythm.replace('n', 't'); // e.g. 8n -> 8t
		}
		return currentRhythm;
	}

	function setGroove(g: 'straight' | 'swing' | 'trap') {
		currentGroove = g;
		
		if (g === 'swing') {
			Tone.Transport.swing = 0.5;
			Tone.Transport.swingSubdivision = currentRhythm === '16n' ? '16n' : '8n';
		} else {
			Tone.Transport.swing = 0;
		}

		// Re-schedule everything
		updateKickPattern();
		setRhythm(currentRhythm);
	}

	function updateKickPattern() {
		if (kickRepeatId !== null) {
			Tone.Transport.clear(kickRepeatId);
		}

		if (currentGroove === 'trap' || currentSectionName === 'B') {
			// Trap Pattern: Kick on 1 & 3, Snare on 2 & 4 (Half-time feel)
			kickRepeatId = Tone.Transport.scheduleRepeat((time) => {
				kickSynth.triggerAttackRelease('C1', '8n', time);
				
				// Snare on 2 and 4 (offset by a quarter note)
				const quarter = Tone.Time('4n').toSeconds();
				snareSynth.triggerAttackRelease('8n', time + quarter);

				Tone.Draw.schedule(() => {
					currentBeat = (currentBeat + 2) % 4;
				}, time);
			}, "2n");
		} else {
			// Standard 4-on-the-floor
			kickRepeatId = Tone.Transport.scheduleRepeat((time) => {
				kickSynth.triggerAttackRelease('C1', '8n', time);
				Tone.Draw.schedule(() => {
					currentBeat = (currentBeat + 1) % 4;
				}, time);
			}, '4n');
		}
	}

	function setRhythm(r: '4n' | '8n' | '16n') {
		currentRhythm = r;
		
		if (currentGroove === 'swing') {
			Tone.Transport.swingSubdivision = r === '16n' ? '16n' : '8n';
		}
		
		const actualInterval = getActualInterval();

		if (player && audioStarted) {
			if (repeatEventId !== null) {
				Tone.Transport.clear(repeatEventId);
			}
			
			repeatEventId = Tone.Transport.scheduleRepeat((time) => {
				const duration = Tone.Time(actualInterval).toSeconds();
				player!.start(time, 0, duration);
			}, actualInterval, '@4n');
			console.log(`[Playback] Rhythm update: ${actualInterval} (${currentGroove})`);
		}
	}

	function applySectionSettings(section: 'A' | 'B') {
		if (section === 'A') {
			setRhythm('4n');
			setGroove('straight');
			isDelayOn = false; delay.wet.value = 0;
			isReverbOn = false; reverb.wet.value = 0;
			// A is quieter melstically
			bassChannel.mute = false;
			chordChannel.mute = true;
		} else {
			setRhythm('16n');
			setGroove('trap');
			isDelayOn = true; delay.wet.value = 0.5;
			isReverbOn = true; reverb.wet.value = 0.6;
			// B is full melodic
			bassChannel.mute = false;
			chordChannel.mute = false;
		}
		updateKickPattern();
	}

	const chordsTable: Record<string, string[]> = {
		'Am': ['A2', 'C3', 'E3'],
		'F': ['F2', 'A2', 'C3'],
		'C': ['C3', 'E3', 'G3'],
		'G': ['G2', 'B2', 'D3']
	};

	function toggleArranger() {
		isArrangerActive = !isArrangerActive;
		if (isArrangerActive) {
			currentBarCount = 0;
			currentSectionName = 'A';
			
			arrangerEventId = Tone.Transport.scheduleRepeat((time) => {
				Tone.Draw.schedule(() => {
					currentBarCount = (currentBarCount + 1) % 32;
					currentSectionName = currentBarCount < 16 ? 'A' : 'B';
					
					// Update Chord Progression (Am - F - C - G, each for 4 bars)
					const chordIndex = Math.floor(currentBarCount / 4) % 4;
					currentChordName = ["Am", "F", "C", "G"][chordIndex];
				}, time);

				if (currentBarCount === 0) {
					applySectionSettings('A');
				} else if (currentBarCount === 16) {
					applySectionSettings('B');
				}

				// Trigger Chord & Bass on each bar start
				const currentChord = ["Am", "F", "C", "G"][Math.floor(currentBarCount / 4) % 4];
				const notes = chordsTable[currentChord];
				
				// Play Root Bass
				bassSynth.triggerAttackRelease(notes[0], "2n", time);
				
				// Play Chord if in Section B
				if (currentSectionName === 'B') {
					chordSynth.triggerAttackRelease(notes, "1n", time);
				}
			}, "1n");
			
			applySectionSettings('A');
		} else {
			if (arrangerEventId !== null) {
				Tone.Transport.clear(arrangerEventId);
				arrangerEventId = null;
			}
			// Reset mutes when turning off arranger
			bassChannel.mute = false;
			chordChannel.mute = false;
		}
	}

	function toggleReverb() {
		isReverbOn = !isReverbOn;
		reverb.wet.value = isReverbOn ? 0.6 : 0;
	}

	function toggleDelay() {
		isDelayOn = !isDelayOn;
		delay.wet.value = isDelayOn ? 0.5 : 0;
	}

	function resizeCanvas() {
		if (canvas) {
			canvas.width = canvas.parentElement!.clientWidth;
			canvas.height = canvas.parentElement!.clientHeight;
		}
	}

	async function checkSharedSession() {
		const hash = window.location.hash.substring(1);
		if (!hash) return;

		try {
			console.log("[Share] Found shared session. Decoding...");
			// Decode URL-safe Base64
			const jsonStr = decodeURIComponent(atob(hash));
			const state = JSON.parse(jsonStr);

			// Restore Mixer
			vocalVolume = state.vocalVolume;
			drumVolume = state.drumVolume;
			bassVolume = state.bassVolume;
			chordVolume = state.chordVolume;
			masterVolume = state.masterVolume;

			// Restore Sequencing
			currentRhythm = state.currentRhythm;
			currentGroove = state.currentGroove;
			isArrangerActive = state.isArrangerActive;
			isReverbOn = state.isReverbOn;
			isDelayOn = state.isDelayOn;

			// Restore Audio
			if (state.audioBase64) {
				console.log("[Share] Restoring audio data...");
				const res = await fetch(state.audioBase64);
				const buffer = await res.arrayBuffer();
				const audioBuffer = await Tone.context.decodeAudioData(buffer);
				
				if (player) player.dispose();
				player = new Tone.GrainPlayer(audioBuffer);
				player.connect(delay);
				
				// Re-init rhythm triggering
				setRhythm(currentRhythm);
				console.log("[Share] Session restored successfully.");
			}
		} catch (err) {
			console.error("[Share] Failed to restore shared session:", err);
		}
	}

	async function shareProject() {
		if (!player || !lastSavedBlob) {
			alert("Please record something first!");
			return;
		}

		try {
			console.log("[Share] Encoding session...");
			
			// Use FileReader to get base64 from current audio blob
			const reader = new FileReader();
			reader.readAsDataURL(lastSavedBlob);
			
			reader.onloadend = () => {
				const audioBase64 = reader.result as string;
				
				const state = {
					vocalVolume,
					drumVolume,
					bassVolume,
					chordVolume,
					masterVolume,
					currentRhythm,
					currentGroove,
					isArrangerActive,
					isReverbOn,
					isDelayOn,
					audioBase64
				};

				const jsonStr = JSON.stringify(state);
				const hash = btoa(encodeURIComponent(jsonStr));
				
				window.location.hash = hash;
				
				// Copy to clipboard
				navigator.clipboard.writeText(window.location.href);
				alert("Project link copied to clipboard!");
				console.log("[Share] Project shared via URL hash.");
			};
		} catch (err) {
			console.error("[Share] Global sharing error:", err);
		}
	}

	function startVisualizer() {
		let frameCount = 0;
		const draw = () => {
			animationId = requestAnimationFrame(draw);
			if (!ctx || !analyser || !canvas) return;

			const data = analyser.getValue() as Float32Array;
			const width = canvas.width;
			const height = canvas.height;
			const cx = width / 2;
			const cy = height / 2;

			// Debug: Log max value every 60 frames (1 sec)
			if (frameCount++ % 60 === 0) {
				let maxVal = -Infinity;
				for (let i = 0; i < data.length; i++) {
					if (data[i] > maxVal) maxVal = data[i];
				}
				console.log(`[Visualizer] Max FFT Value: ${maxVal.toFixed(2)} dB`);
			}

			ctx.clearRect(0, 0, width, height);

			let bassSum = 0;
			for(let i = 0; i < 10; i++) {
				bassSum += Math.max(0, (data[i] + 100) / 100);
			}
			const bassIntensity = bassSum / 10;
			const baseRadius = Math.min(width, height) * 0.25 + (bassIntensity * 40);

			const color = isRecording ? '#f43f5e' : '#818cf8';
			const glowColor = isRecording ? 'rgba(244, 63, 94, 0.4)' : 'rgba(129, 140, 248, 0.3)';

			ctx.beginPath();
			ctx.lineWidth = 3;
			ctx.strokeStyle = color;
			ctx.shadowBlur = 15;
			ctx.shadowColor = glowColor;

			const bufferLength = data.length;
			for (let i = 0; i < bufferLength; i++) {
				const amplitude = Math.max(0, (data[i] + 100) / 100);
				const angle = (i / bufferLength) * Math.PI * 2;
				const offset = amplitude * 80;
				
				const r = baseRadius + offset;
				const x = cx + Math.cos(angle) * r;
				const y = cy + Math.sin(angle) * r;

				if (i === 0) ctx.moveTo(x, y);
				else ctx.lineTo(x, y);
			}
			ctx.closePath();
			ctx.stroke();
		};
		draw();
	}

	async function initAudio() {
		console.log("[Init] Starting AudioContext...");
		await Tone.start();
		console.log("[Init] Tone.js AudioContext started.");

		try {
			console.log("[Init] Requesting microphone access...");
			const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
			console.log("[Init] Microphone access granted.");
			
			mediaRecorder = new MediaRecorder(stream);
			
			mediaRecorder.ondataavailable = (event) => {
				if (event.data.size > 0) {
					audioChunks.push(event.data);
				}
			};

			mediaRecorder.onstop = async () => {
				console.log("[Record] MediaRecorder stopped. Processing blobs...");
				const audioBlob = new Blob(audioChunks, { type: 'audio/webm' });
				lastSavedBlob = audioBlob; // Save for sharing
				audioChunks = [];
				console.log(`[Record] Blob created. Size: ${audioBlob.size} bytes`);

				try {
					console.log("[Record] Converting Blob to ArrayBuffer...");
					const arrayBuffer = await audioBlob.arrayBuffer();
					
					console.log("[Record] Decoding AudioData via Tone.context...");
					// Decode the ArrayBuffer into a native AudioBuffer
					const audioBuffer = await Tone.context.decodeAudioData(arrayBuffer);
					console.log(`[Record] AudioBuffer decoded successfully. Duration: ${audioBuffer.duration}`);

					if (player) {
						console.log("[Playback] Disposing old Tone.GrainPlayer...");
						player.dispose();
					}

					console.log("[Playback] Creating new Tone.GrainPlayer with AudioBuffer...");
					player = new Tone.GrainPlayer(audioBuffer);
					
					// Connect player to the spatial FX chain (delay -> reverb -> vocalChannel -> Limiter)
					player.connect(delay);
					
					// Parallel connection to the visualizer for individual gain analysis if needed, 
					// but here we let the limiter output drive the main visualizer.
					// If we want vocal-only visuals, we'd connect here: player.connect(analyser);
					
					// Setup rhythmic triggering
					setRhythm(currentRhythm);
				} catch (err) {
					console.error("[Playback] Failed to decode audio or create Tone.Player:", err);
				}
			};

		} catch (err) {
			console.error("[Init] Error accessing microphone:", err);
		}

		Tone.Transport.start();
		console.log("[Init] Transport started (Kick drum should be audible).");
		audioStarted = true;
	}

	function handleRecordDown(e: Event) {
		e.preventDefault();
		if (!audioStarted || !mediaRecorder) return;
		
		console.log("[Record] User pressed RECORD button.");
		
		if (mediaRecorder.state === 'inactive') {
			audioChunks = []; // Clear previous chunks
			isRecording = true;
			mediaRecorder.start();
			console.log("[Record] MediaRecorder started.");
		}
	}

	function handleRecordUp(e: Event) {
		e.preventDefault();
		if (!isRecording || !mediaRecorder) return;
		
		console.log("[Record] User released RECORD button.");
		
		if (mediaRecorder.state === 'recording') {
			isRecording = false;
			mediaRecorder.stop();
		}
	}
</script>

<svelte:window onresize={resizeCanvas} />

<div class="flex flex-col h-screen w-screen bg-zinc-950 overflow-hidden text-zinc-100 font-['Outfit']">
	
	<!-- Top: Visualizer Area (60%) -->
	<section class="relative h-[60%] w-full flex flex-col items-center justify-center overflow-hidden border-b border-white/5">
		<!-- Header / Beat Indicator (Overlay) -->
		<div class="absolute top-8 left-8 right-8 flex items-center justify-between z-20 pointer-events-none">
			<div class="flex gap-4">
				{#each [0, 1, 2, 3] as beat}
					<div class="h-1.5 w-10 rounded-full transition-all duration-100 {currentBeat === beat ? 'bg-indigo-400 shadow-[0_0_15px_rgba(129,140,248,0.5)]' : 'bg-white/10'}"></div>
				{/each}
			</div>
			<div class="text-indigo-400 font-mono font-bold text-xl tracking-tighter">
				128 BPM
			</div>
		</div>

		<!-- Arranger Status Overlay -->
		{#if isArrangerActive}
			<div class="absolute top-20 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center gap-1">
				<div class="px-4 py-1.5 rounded-full bg-indigo-500/20 border border-indigo-500/40 backdrop-blur-md shadow-[0_0_20px_rgba(99,102,241,0.2)]">
					<span class="text-indigo-400 font-black text-[10px] tracking-[0.3em] uppercase">
						Section {currentSectionName} • Bar {Math.floor(currentBarCount % 8) + 1}/8 • Chord: {currentChordName}
					</span>
				</div>
				<div class="w-48 h-1 bg-white/5 rounded-full overflow-hidden mt-2">
					<div class="h-full bg-indigo-500 transition-all duration-300" style="width: {(currentBarCount / 32) * 100}%"></div>
				</div>
			</div>
		{/if}

		<!-- Share & Master Volume (Auxiliary Controls) -->
		<div class="absolute top-8 right-8 flex gap-4 z-20">
			<button onclick={shareProject} class="px-4 py-2 rounded-lg bg-emerald-500/10 border border-emerald-500/30 text-emerald-400 text-[10px] font-black tracking-widest uppercase hover:bg-emerald-500/20 transition-all">SHARE</button>
			<button onclick={toggleArranger} class="px-4 py-2 rounded-lg {isArrangerActive ? 'bg-indigo-500 text-white' : 'bg-white/5 text-white/40'} border border-white/10 text-[10px] font-black tracking-widest uppercase transition-all">{isArrangerActive ? 'ARRANGER: ON' : 'ARRANGER: OFF'}</button>
		</div>

		<!-- Canvas Background -->
		<div class="absolute inset-0 pointer-events-none z-0">
			<canvas bind:this={canvas} class="w-full h-full"></canvas>
		</div>

		<!-- FX Toggles (Floating) -->
		<div class="absolute left-8 bottom-8 flex flex-col gap-3 z-20">
			<button onclick={toggleDelay} class="w-12 h-12 rounded-full border-2 transition-all duration-200 {isDelayOn ? 'bg-cyan-500/20 border-cyan-400 text-cyan-400 shadow-[0_0_15px_rgba(34,211,238,0.4)]' : 'bg-zinc-900 border-white/10 text-white/30'} flex items-center justify-center text-[10px] font-black uppercase tracking-tighter">DLY</button>
			<button onclick={toggleReverb} class="w-12 h-12 rounded-full border-2 transition-all duration-200 {isReverbOn ? 'bg-fuchsia-500/20 border-fuchsia-400 text-fuchsia-400 shadow-[0_0_15px_rgba(232,121,249,0.4)]' : 'bg-zinc-900 border-white/10 text-white/30'} flex items-center justify-center text-[10px] font-black uppercase tracking-tighter">RVB</button>
		</div>

		<!-- Groove/Rhythm Toggles (Floating) -->
		<div class="absolute right-8 bottom-8 flex flex-col items-end gap-3 z-20">
			<div class="flex bg-black/40 p-1 rounded-lg border border-white/5 backdrop-blur-md">
				{#each ["4n", "8n", "16n"] as r}
					<button onclick={() => setRhythm(r as any)} class="px-3 py-1 text-[9px] font-black rounded-md transition-all {currentRhythm === r ? 'bg-white/20 text-white' : 'text-white/20 hover:text-white/40'}">{r.replace('n', '')}</button>
				{/each}
			</div>
			<div class="flex bg-black/40 p-1 rounded-lg border border-white/5 backdrop-blur-md">
				{#each ["straight", "swing", "trap"] as g}
					<button onclick={() => setGroove(g as any)} class="px-3 py-1 text-[9px] font-black rounded-md transition-all uppercase tracking-widest {currentGroove === g ? 'bg-rose-500 text-white' : 'text-white/20 hover:text-white/40'}">{g.substring(0,3)}</button>
				{/each}
			</div>
		</div>

		<!-- Centered App Title -->
		<div class="relative z-10 text-center pointer-events-none opacity-10">
			<h2 class="text-8xl font-black text-white italic tracking-tighter uppercase select-none">EasyM</h2>
		</div>
	</section>

	<!-- Bottom: DJ Mixer Area (40%) -->
	<section class="h-[40%] w-full bg-zinc-900/40 backdrop-blur-3xl z-30 p-6 flex items-center justify-center shadow-[0_-20px_50px_rgba(0,0,0,0.5)]">
		<div class="max-w-5xl w-full h-full flex gap-4 md:gap-8">
			
			<!-- Track 1: VOCAL (Red) -->
			<div class="flex-grow flex flex-col items-center gap-4">
				<span class="text-[10px] font-black tracking-[0.2em] text-rose-500 uppercase">Input / Voc</span>
				<div class="relative flex-grow flex items-center justify-center w-20">
					<!-- Fader Track -->
					<div class="absolute inset-y-0 w-1 bg-zinc-800 rounded-full">
						<div class="absolute bottom-0 w-full bg-rose-500 shadow-[0_0_10px_rgba(244,63,94,0.5)] rounded-full transition-all" style="height: {(vocalVolume + 60) / 66 * 100}%"></div>
					</div>
					<!-- Custom Vertical Range -->
					<input type="range" min="-60" max="6" step="1" bind:value={vocalVolume} class="vertical-fader" />
				</div>
				<button 
					onmousedown={handleRecordDown}
					onmouseup={handleRecordUp}
					onmouseleave={handleRecordUp}
					ontouchstart={handleRecordDown}
					ontouchend={handleRecordUp}
					class="w-20 h-20 rounded-full border-4 flex flex-col items-center justify-center transition-all duration-200 active:scale-95 shadow-xl
						{isRecording ? 'bg-rose-500 border-rose-400 shadow-[0_0_30px_rgba(244,63,94,0.4)]' : 'bg-transparent border-rose-500/40 hover:border-rose-500'}"
				>
					<span class="text-[10px] font-black tracking-widest {isRecording ? 'text-white' : 'text-rose-500'}">REC</span>
				</button>
			</div>

			<!-- Track 2: DRUM (Blue) -->
			<div class="flex-grow flex flex-col items-center gap-4">
				<span class="text-[10px] font-black tracking-[0.2em] text-indigo-400 uppercase">Beat / Drum</span>
				<div class="relative flex-grow flex items-center justify-center w-20">
					<div class="absolute inset-y-0 w-1 bg-zinc-800 rounded-full">
						<div class="absolute bottom-0 w-full bg-indigo-500 shadow-[0_0_10px_rgba(129,140,248,0.5)] rounded-full transition-all" style="height: {(drumVolume + 60) / 66 * 100}%"></div>
					</div>
					<input type="range" min="-60" max="6" step="1" bind:value={drumVolume} class="vertical-fader" />
				</div>
				<button 
					onclick={() => drumVolume = drumVolume > -50 ? -60 : 0}
					class="w-20 h-20 rounded-full border-4 border-indigo-500/40 hover:border-indigo-500 flex flex-col items-center justify-center transition-all active:scale-95 {drumVolume > -50 ? 'bg-indigo-500/10' : 'opacity-30'}"
				>
					<span class="text-[10px] font-black tracking-widest text-indigo-400 uppercase">Drum</span>
				</button>
			</div>

			<!-- Track 3: BASS (Green) -->
			<div class="flex-grow flex flex-col items-center gap-4">
				<span class="text-[10px] font-black tracking-[0.2em] text-emerald-400 uppercase">Low / Bass</span>
				<div class="relative flex-grow flex items-center justify-center w-20">
					<div class="absolute inset-y-0 w-1 bg-zinc-800 rounded-full">
						<div class="absolute bottom-0 w-full bg-emerald-500 shadow-[0_0_10px_rgba(16,185,129,0.5)] rounded-full transition-all" style="height: {(bassVolume + 60) / 66 * 100}%"></div>
					</div>
					<input type="range" min="-60" max="6" step="1" bind:value={bassVolume} class="vertical-fader" />
				</div>
				<button 
					onclick={() => bassVolume = bassVolume > -50 ? -60 : -6}
					class="w-20 h-20 rounded-full border-4 border-emerald-500/40 hover:border-emerald-500 flex flex-col items-center justify-center transition-all active:scale-95 {bassVolume > -50 ? 'bg-emerald-500/10' : 'opacity-30'}"
				>
					<span class="text-[10px] font-black tracking-widest text-emerald-400 uppercase">Bass</span>
				</button>
			</div>

			<!-- Track 4: CHORDS (Yellow) -->
			<div class="flex-grow flex flex-col items-center gap-4">
				<span class="text-[10px] font-black tracking-[0.2em] text-amber-400 uppercase">Harmony / Chd</span>
				<div class="relative flex-grow flex items-center justify-center w-20">
					<div class="absolute inset-y-0 w-1 bg-zinc-800 rounded-full">
						<div class="absolute bottom-0 w-full bg-amber-500 shadow-[0_0_10px_rgba(245,158,11,0.5)] rounded-full transition-all" style="height: {(chordVolume + 60) / 66 * 100}%"></div>
					</div>
					<input type="range" min="-60" max="6" step="1" bind:value={chordVolume} class="vertical-fader" />
				</div>
				<button 
					onclick={() => chordVolume = chordVolume > -50 ? -60 : -12}
					class="w-20 h-20 rounded-full border-4 border-amber-500/40 hover:border-amber-500 flex flex-col items-center justify-center transition-all active:scale-95 {chordVolume > -50 ? 'bg-amber-500/10' : 'opacity-30'}"
				>
					<span class="text-[10px] font-black tracking-widest text-amber-400 uppercase">Chd</span>
				</button>
			</div>

			<!-- Global Master (Rightmost) -->
			<div class="flex flex-col items-center gap-4 pl-6 border-l border-white/10 ml-4 hidden md:flex">
				<span class="text-[10px] font-black tracking-[0.2em] text-white/40 uppercase">Out</span>
				<div class="relative flex-grow flex items-center justify-center w-12">
					<div class="absolute inset-y-0 w-2 bg-black rounded-full border border-white/5"></div>
					<input type="range" min="-60" max="0" step="1" bind:value={masterVolume} class="vertical-fader opacity-50 hover:opacity-100 transition-opacity" />
				</div>
				<div class="h-20 w-12 bg-white/5 rounded-2xl flex items-center justify-center border border-white/5">
					<div class="w-1.5 h-12 bg-zinc-800 rounded-full relative overflow-hidden">
						<div class="absolute bottom-0 w-full bg-indigo-400 transition-all duration-75" style="height: {(currentBeat + 1) * 25}%"></div>
					</div>
				</div>
			</div>

		</div>
	</section>

	<!-- Initialization Overlay -->
	{#if !audioStarted}
		<div class="fixed inset-0 z-50 flex items-center justify-center bg-zinc-950/95 backdrop-blur-xl">
			<button onclick={initAudio} class="group flex flex-col items-center gap-10 hover:scale-105 transition-transform duration-500">
				<div class="w-48 h-48 rounded-full bg-indigo-600 flex items-center justify-center text-white shadow-[0_0_100px_rgba(79,70,229,0.4)] group-hover:shadow-[0_0_120px_rgba(79,70,229,0.6)] relative overflow-hidden">
					<div class="absolute inset-0 bg-gradient-to-tr from-white/20 to-transparent"></div>
					<svg xmlns="http://www.w3.org/2000/svg" width="96" height="96" viewBox="0 0 24 24" fill="currentColor" class="relative z-10 drop-shadow-2xl"><path d="m7 4 12 8-12 8V4z"/></svg>
				</div>
				<div class="text-center">
					<div class="text-6xl font-black text-white mb-4 tracking-tighter uppercase italic group-hover:tracking-widest transition-all duration-700">Initialize</div>
					<div class="text-white/30 text-xs tracking-[0.5em] uppercase font-bold">EDM DJ Sampler v2.0</div>
				</div>
			</button>
		</div>
	{/if}
</div>

<style>
	:global(body) {
		background-color: #09090b;
		user-select: none;
		overflow: hidden;
		margin: 0;
	}

	.vertical-fader {
		-webkit-appearance: slider-vertical;
		appearance: slider-vertical;
		background: transparent;
		cursor: ns-resize;
		width: 12px;
		height: 100%;
		outline: none;
	}

	input[type='range']::-webkit-slider-thumb {
		-webkit-appearance: none;
		appearance: none;
		width: 48px;
		height: 20px;
		background: #18181b;
		border: 1px solid rgba(255, 255, 255, 0.2);
		border-radius: 2px;
		cursor: ns-resize;
		box-shadow: 0 4px 10px rgba(0, 0, 0, 0.8), inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	input[type='range']::-moz-range-thumb {
		width: 48px;
		height: 20px;
		background: #18181b;
		border: 1px solid rgba(255, 255, 255, 0.2);
		border-radius: 2px;
		cursor: ns-resize;
		box-shadow: 0 4px 10px rgba(0, 0, 0, 0.8), inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	input[type='range']::-webkit-slider-runnable-track {
		background: transparent;
	}
</style>
