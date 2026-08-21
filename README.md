```typescript
/**
 * Luca D. Mendoza | Full-Stack Engineer
 * 
 * Specialized in Angular architecture, scalable backend development, and product engineering. 
 * Open to freelance projects and collaboration opportunities.
 */

interface Experience {
  company: string;
  role: string;
  period: string;
  type: string;
  description: string;
  stack: string[];
}

interface Project {
  name: string;
  role: string;
  description: string;
  stack: string[];
}

class Profile {
  public name = 'Luca D. Mendoza';
  public title = 'Full-Stack Engineer';

  public aboutMe: string[] = [
    'Full-Stack Developer with over 5 years of experience building web platforms and digital products in production.',
    'Proven track record in end-to-end development of digital wallets, payment systems, B2B platforms, e-commerce, and logistics solutions.',
    'Covering everything from conceiving reactive and modular Angular interfaces to implementing backend services and REST APIs/WebSockets with NestJS and Go, alongside relational database modeling and product-impact driven engineering.'
  ];

  public experience: Experience[] = [
    {
      company: 'Eventloop.ar',
      role: 'Co-founder & Full-Stack Developer',
      period: 'DEC 2023 – PRESENT',
      type: 'Independent Professional',
      description: 'Web platform development from initial stages, leading the Angular UI construction from day one while collaborating on backend engineering tasks.',
      stack: ['Angular Material', 'Angular', 'NgRx', 'CSS', 'Git', 'ClickUp', 'Figma', 'HTML', 'Tailwind', 'TypeScript']
    },
    {
      company: 'XTECHARG',
      role: 'Lead Full-Stack Engineer',
      period: 'JUL 2025 – MAR 2026',
      type: 'Freelance Professional',
      description: 'Technical leadership and end-to-end development of high-performance B2B SaaS platform. Modular architecture, payment gateways, AI chat assistant, and advanced store configuration.',
      stack: ['Angular', 'NestJS', 'PostgreSQL', 'TypeORM', 'OAuth2/Google API', 'Docker', 'Dokploy', 'Angular Material', 'Tailwind CSS', 'GitHub Actions', 'OpenAI API']
    },
    {
      company: 'Los Jazmines',
      role: 'Lead Full-Stack Engineer',
      period: 'OCT 2024 – JUN 2025',
      type: 'Freelance Professional',
      description: 'Full-stack e-commerce & membership management platform featuring a real-time digital catalog, Mercado Pago multi-payment gateway integration with async webhooks, dynamic cart state management with Angular Signals, and administrative backoffice.',
      stack: ['Angular Standalone', 'NestJS', 'PostgreSQL', 'Mercado Pago API', 'Tailwind CSS', 'Docker']
    },
    {
      company: 'Siete Ideas',
      role: 'Frontend Web Developer',
      period: 'FEB 2022 - MAR 2026',
      type: 'Full-time',
      description: 'End-to-end web engineering with Angular across Fintech digital wallets, public transport top-up integrations, B2B MVPs, and production logistics platforms.',
      stack: ['Angular Material', 'Angular', 'CSS', 'Fuse', 'Git', 'HTML', 'Jasmine', 'Karma', 'Scrum', 'TypeScript']
    }
  ];

  public projects: Project[] = [
    {
      name: 'Portfolio',
      role: 'Web Frontend Engineer',
      description: 'Developed and designed a portfolio website using Angular and Angular Material. This project showcases various frontend skills, including the use of CSS/SCSS for styling and Git/GitHub for version control. The site is fully responsive and optimized for performance, offering an engaging and interactive user experience.',
      stack: ['Angular 9 → 19', 'Angular Material', 'Tailwind CSS', 'CSS', 'SCSS', 'HTML', 'JavaScript', 'TypeScript', 'RxJS', 'Node.js', 'NestJS', 'GraphQL', 'Docker', 'CI/CD (GitHub Actions)', 'Git', 'GitHub', 'DBeaver', 'ClickUp', 'Jira', 'Trello', 'Scrum', 'GitGraph (VS Code)']
    },
    {
      name: 'Gamezonia',
      role: 'Web Engineer',
      description: 'Developed a comprehensive e-commerce platform using the MEAN stack (MongoDB, Express.js, Angular, Node.js) combined with GraphQL. The project involved implementing payment processing with Stripe, automatic email notifications with Nodemailer, and deploying the application on various platforms including Netlify, Heroku, and MongoDB Atlas.',
      stack: ['Angular', 'Express.js', 'GraphQL', 'Heroku', 'MongoDB', 'Netlify', 'Node.js', 'Nodemailer', 'Stripe']
    }
  ];

  public letConnect() {
    return {
      status: "I'm currently open to freelance and remote opportunities — especially exciting Angular, NestJS or full-stack focused projects. If you have something in mind, feel free to reach out.",
      email: 'mendoza.d.luca@gmail.com',
      portfolio: '[https://lucadmendoza.dev/](https://lucadmendoza.dev/)'
    };
  }
}

export const luca = new Profile();
