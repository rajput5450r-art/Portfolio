<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab Assignment - Styled Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Roboto+Slab:wght@400;600&display=swap" rel="stylesheet">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
        }
 
        /* Header Styling */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem 0;
            text-align: center;
            position: relative;
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        h1 {
            font-family: 'Roboto Slab', serif;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.2rem;
            font-weight: 300;
            opacity: 0.9;
        }

        /* Navigation Styling */
        nav {
            background-color: #2c3e50;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: center;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: background-color 0.3s ease;
        }

        nav a:hover {
            background-color: #34495e;
        }

        /* Main Content Sections */
        main {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 2rem;
        }

        section {
            background: white;
            margin-bottom: 2rem;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            border: 1px solid #e9ecef;
        }

        section h2 {
            font-family: 'Roboto Slab', serif;
            color: #2c3e50;
            margin-bottom: 1.5rem;
            font-size: 2rem;
            border-bottom: 3px solid #667eea;
            padding-bottom: 0.5rem;
        }

        /* About Section */
        #about {
            background: linear-gradient(to right, #f8f9fa, #e9ecef);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            align-items: center;
        }

        .profile-img {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #667eea;
            justify-self: center;
        }

        /* Skills Section */
        .skills-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1rem;
        }

        .skills-table th,
        .skills-table td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid #dee2e6;
        }

        .skills-table th {
            background-color: #667eea;
            color: white;
            font-weight: 600;
        }

        .skills-table tr:nth-child(even) {
            background-color: #f8f9fa;
        }

        .skills-table tr:hover {
            background-color: #e9ecef;
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 1rem;
        }

        .project-card {
            background: #f8f9fa;
            padding: 1.5rem;
            border-radius: 8px;
            border-left: 4px solid #764ba2;
            transition: transform 0.3s ease;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-card h3 {
            color: #2c3e50;
            margin-bottom: 0.5rem;
        }

        /* Contact Section */
        .contact-form {
            max-width: 600px;
            margin-top: 1rem;
        }

        .form-group {
            margin-bottom: 1rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: #2c3e50;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid #dee2e6;
            border-radius: 6px;
            font-family: 'Inter', sans-serif;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #667eea;
        }

        /* Button Styling */
        .btn {
            display: inline-block;
            padding: 0.75rem 1.5rem;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-decoration: none;
            border: none;
            border-radius: 25px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
        }

        .submit-btn {
            background: linear-gradient(135deg, #27ae60 0%, #2ecc71 100%);
        }

        /* Visual Separators */
        .separator {
            margin: 3rem 0;
            border: none;
            height: 2px;
            background: linear-gradient(to right, transparent, #667eea, transparent);
        }

        /* Back to Top Button */
        #back-to-top {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50%;
            font-size: 1.2rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s ease;
            z-index: 99;
        }

        #back-to-top.show {
            opacity: 1;
            visibility: visible;
        }

        /* Footer */
        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 2rem 0;
            margin-top: 2rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .about-content {
                grid-template-columns: 1fr;
                text-align: center;
            }
            
            .profile-img {
                justify-self: center;
            }
            
            nav ul {
                flex-direction: column;
                gap: 1rem;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            section {
                padding: 1.5rem;
            }
        }

        @media (max-width: 480px) {
            .header-content, .nav-container, main {
                padding: 0 1rem;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            #back-to-top {
                bottom: 1rem;
                right: 1rem;
                width: 40px;
                height: 40px;
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="header-content">
            <h1>RISHABH SINGH RAJPUT</h1>
            <p class="subtitle">Full Stack Developer & UI/UX Designer</p>
        </div>
    </header>

    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Main Content -->
    <main>
        <!-- About Section -->
        <section id="about">
            <h2>About Me</h2>
            <div class="about-content">
                <img src="https://placehold.co/200x200/667eea/ffffff?text=RSR" alt="Profile" class="profile-img">
                <div>
                    <p>Hello! I'm Rishabh Singh Rajput, a passionate full-stack developer with over 5 years of experience creating modern web applications. I specialize in React, Node.js, and cloud technologies.</p>
                    <p>When I'm not coding, you can find me hiking, reading tech blogs, or contributing to open-source projects.</p>
                    <button class="btn" style="margin-top: 1rem;">Download Resume</button>
                </div>
            </div>
        </section>

        <hr class="separator">

        <!-- Skills Section -->
        <section id="skills">
            <h2>Technical Skills</h2>
            <table class="skills-table">
                <thead>
                    <tr>
                        <th>Category</th>
                        <th>Technologies</th>
                        <th>Proficiency</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Frontend</td>
                        <td>HTML5, CSS3, JavaScript, React, Vue.js</td>
                        <td>Expert</td>
                    </tr>
                    <tr>
                        <td>Backend</td>
                        <td>Node.js, Express, Python, Django</td>
                        <td>Advanced</td>
                    </tr>
                    <tr>
                        <td>Database</td>
                        <td>MongoDB, PostgreSQL, MySQL</td>
                        <td>Intermediate</td>
                    </tr>
                    <tr>
                        <td>DevOps</td>
                        <td>Docker, AWS, Git, CI/CD</td>
                        <td>Intermediate</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <hr class="separator">

        <!-- Projects Section -->
        <section id="projects">
            <h2>Featured Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <h3>E-Commerce Platform</h3>
                    <p>A full-featured online shopping platform built with React and Node.js, featuring payment integration and user authentication.</p>
                    <button class="btn">View Project</button>
                </div>
                <div class="project-card">
                    <h3>Task Management App</h3>
                    <p>A collaborative task management application with real-time updates, drag-and-drop functionality, and team collaboration features.</p>
                    <button class="btn">View Project</button>
                </div>
                <div class="project-card">
                    <h3>Weather Dashboard</h3>
                    <p>An interactive weather dashboard that displays current conditions and forecasts using real-time API data with beautiful visualizations.</p>
                    <button class="btn">View Project</button>
                </div>
            </div>
        </section>

        <hr class="separator">

        <!-- Contact Section -->
        <section id="contact">
            <h2>Contact Me</h2>
            <form class="contact-form">
                <div class="form-group">
                    <label for="name">Name</label>
                    <input type="text" id="name" placeholder="Enter your name">
                </div>
                <div class="form-group">
                    <label for="email">Email</label>
                    <input type="email" id="email" placeholder="Enter your email">
                </div>
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" rows="5" placeholder="Enter your message"></textarea>
                </div>
                <button type="submit" class="btn submit-btn">Send Message</button>
            </form>
        </section>
    </main>

    <!-- Back to Top Button -->
    <button id="back-to-top" title="Back to top">↑</button>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 RISHABH SINGH RAJPUT. All rights reserved.</p>
    </footer>

    <script>
        // Back to top button functionality
        const backToTopButton = document.getElementById('back-to-top');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTopButton.classList.add('show');
            } else {
                backToTopButton.classList.remove('show');
            }
        });
        
        backToTopButton.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Smooth scrolling for navigation links
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>

