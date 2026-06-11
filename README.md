```typescript
import SeniorEngineer from 'mendozaluca';

class Bio extends SeniorEngineer {
  name        = 'Luca Alberto Daniel';
  lastname    = 'Mendoza';
  title       = 'Senior Front-End Engineer';
  location    = 'Tandil, Buenos Aires, Argentina';
  email       = 'mendoza.d.luca@gmail.com';
  web         = 'https://lucadmendoza.dev/';
  openToWork  = true;
  remote      = true;
  description = [
    'Senior Front-End Engineer with 5+ years of experience building',
    'scalable Angular applications. Co-founder of XTECHARG and Event Loop Club.',
    'Focused on clean architecture, performance, and product-driven engineering.'
  ];
}

class Skills extends SeniorEngineer {
  languages  = ['HTML5', 'CSS3', 'SCSS', 'JavaScript', 'TypeScript'];
  frameworks = {
    frontend: ['Angular (9→19)', 'NgRx', 'RxJS', 'Angular Material', 'Tailwind CSS'],
    backend:  ['NestJS', 'Node.js', 'Express.js'],
    database: ['PostgreSQL', 'MongoDB', 'TypeORM'],
    graphql:  ['Apollo GraphQL'],
  };
  devops     = ['Docker', 'Dokploy', 'GitHub Actions', 'CI/CD'];
  auth       = ['OAuth2', 'Google API'];
  ai         = ['OpenAI API'];
  tools      = ['Git', 'GitHub', 'Jira', 'ClickUp', 'Figma', 'Postman', 'DBeaver'];
  methodology = ['Scrum', 'Agile'];
}

class Projects extends SeniorEngineer {
  current = [
    { name: 'XTECHARG',      role: 'Co-founder & Full-Stack Lead', stack: 'Angular, NestJS, PostgreSQL, Docker' },
    { name: 'Event Loop Club', role: 'Co-founder & Frontend Lead',  stack: 'Angular, NgRx, Tailwind CSS'        },
  ];
  portfolio = 'https://lucadmendoza.dev/';
  github    = 'https://github.com/Luca-Mendoza';
}
```
