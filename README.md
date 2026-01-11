d mx-auto">
                Ditulis dengan rindu yang dijaga dan cinta yang tidak melanggar adab. Menanti waktu yang tepat di bawah restu Sang Pemilik Hati.
            </p>
            <div class="text-[10px] tracking-[0.5em] text-zinc-400 uppercase pt-8">
                &copy; 2024 • Rindu di Bululawang
            </div>
        </div>
    </footer>

    <script>
        // Theme Toggle Logic
        const body = document.body;
        const themeToggle = document.getElementById('themeToggle');
        const sunIcon = document.getElementById('sunIcon');
        const moonIcon = document.getElementById('moonIcon');

        themeToggle.addEventListener('click', () => {
            body.classList.toggle('dark-mode');
            sunIcon.classList.toggle('hidden');
            moonIcon.classList.toggle('hidden');
        });

        // Intersection Observer for Animations
        const observerOptions = {
            threshold: 0.1
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Daily Message Generator
        const messages = [
            "Semoga hafalanmu hari ini lancar, Nourin.",
            "Jangan lupa istirahat, perjuanganmu berharga.",
            "Rinduku ada dalam setiap doa yang kupinta.",
            "Semangat mondoknya, calon orang sholehah.",
            "Fokuslah pada ilmumu, biarku jaga hatimu di sini.",
            "Bululawang mungkin jauh, tapi doa tak punya jarak.",
            "Sabar ya, perjumpaan yang indah sedang dipersiapkan.",
            "Semoga Allah memudahkan setiap bait nadhom yang kau hafal."
        ];

        function generateMessage() {
            const el = document.getElementById('dailyMessage');
            el.style.opacity = 0;
            setTimeout(() => {
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                el.innerText = randomMessage;
                el.style.opacity = 1;
            }, 300);
        }

        // Initialize first message
        window.onload = () => {
            generateMessage();
            // Optional: Start a very soft background chime or silence visual cues
        };
    </script>
</body>
</html>
