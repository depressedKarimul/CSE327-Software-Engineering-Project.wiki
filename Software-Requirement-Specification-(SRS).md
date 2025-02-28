# Software Requirements Specification (SRS)

## Project: SkillPro - A Bangladeshi Product Renting System

### Prepared By:
| Student ID  | Name |
|-------------|----------------------|
| 2212047042  | Abdus Samad Sunny    |
| 2211661042  | Jihan Bakshi         |
| 2212688642  | S. M Karimul Hassan  |
| 2212851042  | Fahima Jinnurine Sami |
| 2121325642  | Tahsin Ramisha       |

### Institution:
**North South University**  
Software Engineering (CSE - 327)  
Date: 28 February 2025  

## Revision History
| Revision | Date       | Author(s)               |
|----------|-----------|-------------------------|
| 1.0      | 27.02.2025 | Jihan Bakshi            |
| 2.0      | 27.02.2025 | Fahima Jinnurine Sami   |
| 3.0      | 27.02.2025 | Abdus Samad Sunny      |
| 4.0      | 27.02.2025 | Tahsin Ramisha         |
| 5.0      | 27.02.2025 | S. M Karimul Hassan    |

---



# Software Requirements Specification (SRS)

## Chapter 1: Introduction

In today’s fast-paced digital world, acquiring strong computer science skills is essential for both CS and non-CS students. SkillPro - CS Knowledge Hub is an innovative online platform designed to bridge the gap between aspiring learners and in-demand IT expertise. With 50+ world-class courses taught by experienced instructors, SkillPro offers a structured and interactive learning environment to help students master key areas such as programming, data structures, algorithms, web development, and machine learning.

As technology continues to evolve, SkillPro aims to position itself as a leading provider of job-ready professionals from Bangladesh to the global IT industry. By offering high-quality education, certification, and a strong community-driven learning experience, the platform seeks to empower learners, foster innovation, and contribute to a tech-driven future.

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) document is to outline the functional, performance, and system requirements of SkillPro - CS Knowledge Hub, an advanced online learning platform designed to equip both CS and non-CS students with practical, job-ready skills.

SkillPro aims to bridge the gap between academic learning and real-world industry demands by providing structured, hands-on courses in programming, data structures, algorithms, web development, and machine learning. The platform is built to serve as a scalable and accessible digital learning ecosystem, empowering students, professionals, and educators alike.

By addressing the global IT skills shortage, SkillPro not only enhances employability but also positions Bangladesh as a key player in the global technology workforce. The platform supports instructor-led course creation, interactive learning experiences, and AI-driven personalized recommendations, ensuring an engaging and effective learning process. Through its integrated payment system, certification program, and community-driven discussion forums, SkillPro fosters a self-sustaining, knowledge-sharing network, enabling continuous professional growth and innovation.

## 1.2 Intended Audience

- **Developers:** The SRS will serve as the foundation for the development team to implement the required features and ensure that the system meets the user and business needs.  
- **Testers:** The SRS will guide testers in validating the system's functionalities and ensuring that all features work as expected.  
- **Admins and Stakeholders:** This document will provide an overview of the system’s functionalities, which will help admins and stakeholders understand the system and its capabilities.  

## 1.3 Intended Use

- **Learners:** SkillPro allows learners to browse and enroll in courses to enhance their CS knowledge and skills.  
- **Instructors:** Instructors can create, manage, and analyze their courses on the platform.  
- **Admins:** Admins have the authority to manage users, approve courses, and maintain platform content.  

## 1.4 Product Scope

SkillPro - CS Knowledge Hub is a comprehensive online learning platform designed to equip both CS and non-CS students with practical, industry-relevant skills. The platform offers a scalable, interactive, and accessible learning environment covering key areas like programming, data structures, algorithms, web development, and machine learning. By integrating structured course content, instructor-led training, certification programs, and interactive assessments, SkillPro ensures learners gain the expertise needed to excel in real-world job markets.

### Benefits of the Web Application

- **Accessibility & Flexibility:** Learners can access courses anytime, anywhere, allowing them to learn at their own pace.  
- **Structured & Practical Learning:** Courses are designed to be hands-on and job-oriented, ensuring real-world applicability.  
- **High-Quality Content & Expert Instructors:** Courses are created and delivered by industry professionals and experienced educators.  
- **Interactive Learning Environment:** Features such as quizzes, assignments, live Q&A sessions, and discussion forums promote active learning.  
- **Certification & Career Support:** Learners receive certificates upon course completion, enhancing job prospects.  
- **Monetization for Instructors:** Instructors can create and sell courses, providing a passive income stream while sharing knowledge.  
- **Integrated Payment System:** Secure payment gateways (e.g., bKash, Nagad, and credit cards) facilitate easy course purchases.  
- **Personalized Recommendations:** AI-driven algorithms suggest relevant courses based on learner interests and industry trends.  
- **Community Engagement & Peer Learning:** Students can interact through forums, discussion threads, and Q&A sections.  
- **Bridging the Skill Gap in Bangladesh:** SkillPro equips local students with global IT skills, preparing them for remote jobs, freelancing, and international careers.  

### Objectives of the Web Application

- **Empower Learners with Practical Knowledge:** Provide structured, high-quality courses that equip students with real-world, job-ready skills.  
- **Make Education Accessible & Affordable:** Offer flexible learning solutions that cater to students, professionals, and freelancers.  
- **Foster a Self-Sustaining Learning Ecosystem:** Build a community-driven platform for collaboration and knowledge sharing.  
- **Support Career Growth & Employability:** Provide certifications and industry-recognized credentials to improve job prospects.  
- **Enable Instructors to Share Knowledge & Earn Revenue:** Create a revenue-generating opportunity for educators and professionals.  
- **Ensure Secure & Scalable Learning Infrastructure:** Develop a robust, scalable, and secure platform for thousands of learners.  
- **Promote Innovation & Continuous Learning:** Introduce cutting-edge technologies like AI-driven recommendations, live coding, and analytics.  

## 1.5 Risk Definition

While SkillPro offers a high-value online learning experience, there are several potential risks and challenges associated with its development and implementation:

### Technical Risks

- **Scalability Issues:** The platform must be designed to handle high traffic and ensure smooth performance.  
- **Cybersecurity Threats:** Strong security measures are needed to prevent data breaches, unauthorized access, and cyberattacks.  
- **System Downtime & Performance Bottlenecks:** Ensuring high availability and minimal downtime is crucial for user trust.  
- **Integration Challenges:** Smooth integration with third-party services (e.g., payment gateways, video hosting, and certification systems) is required.  

### Business & Financial Risks

- **Market Competition:** SkillPro will face competition from global e-learning platforms, requiring strong branding and differentiation.  
- **Monetization Challenges:** Balancing free and paid content is crucial for sustainable revenue generation.  
- **Instructor & Content Quality Control:** Maintaining high-quality, up-to-date course materials is critical for user retention.  

### User Experience Risks

- **Low Course Completion Rates:** Many learners fail to complete courses due to lack of engagement or motivation.  
- **Misinformation & Quality Assurance:** Ensuring accurate and reliable content is essential for platform credibility.  
- **User Retention & Engagement:** Features like personalized learning paths and AI-driven content recommendations are needed.  

### Legal & Compliance Risks

- **Intellectual Property & Copyright Issues:** SkillPro must ensure that all course content respects copyright laws.  
- **Data Privacy Regulations:** Compliance with global data protection laws (e.g., GDPR, CCPA) must be maintained.  
- **Refund & Payment Disputes:** A clear refund policy and dispute resolution system are necessary.  

### Risk Mitigation Strategies

To address these risks, SkillPro will implement:

- **Scalable cloud-based architecture** for high availability.  
- **End-to-end encryption, multi-factor authentication (MFA),** and secure payment gateways for cybersecurity.  
- **Regular system monitoring and performance optimization** to prevent downtime.  
- **Content moderation and instructor verification mechanisms** to maintain quality.  
- **AI-driven engagement features, gamification, and interactive assignments** to boost completion rates.  
- **Legal compliance measures, including copyright monitoring and GDPR-compliant data handling.**  

SkillPro aims to revolutionize online learning in Bangladesh and beyond, creating a powerful, accessible, and career-focused educational ecosystem. While challenges exist, proactive risk management and innovative solutions will ensure SkillPro remains a leading digital learning platform.  

---

## Chapter 2: Overall Description
SkillPro is a web-based e-learning platform designed to bridge the gap between aspiring learners and industry-relevant computer science skills. It is intended to provide structured, high-quality learning opportunities for both CS and non-CS students. The platform offers a combination of instructional content, interactive learning tools, and community engagement features to create a seamless learning experience.

SkillPro operates as a standalone system but can integrate with external payment gateways, authentication services, and video hosting platforms. It is accessible across multiple devices and ensures a user-friendly interface with responsive design principles.

## 2.1 Product Functions
The SkillPro platform provides the following core functionalities:

1. **User Authentication & Management**
   - User registration (students, instructors, and admins)
   - Role-based authentication (student, instructor, admin)
   - Profile management (update personal details, change passwords, and delete accounts)
   - Secure login/logout system with password recovery via email

2. **Course Management**
   - Course creation, editing, and deletion by instructors
   - Uploading and organizing course materials (videos, PDFs, quizzes)
   - Course approval system handled by the admin

3. **Course Browsing & Enrollment**
   - Course search using keywords, categories, and filters
   - Course details page with syllabus, instructor bio, and ratings
   - Enrollment system for free and paid courses

4. **Learning System**
   - Video player integration for online lessons
   - Quiz and assessment system to test knowledge
   - Certificate generation upon successful course completion

5. **Payment & Transactions**
   - Secure payment gateway integration (bKash, Nagad, etc.)
   - Purchase history tracking and invoice generation

6. **Community & Communication Features**
   - Internal messaging system for students, instructors, and admins
   - Course-specific discussion forums and Q&A sections
   - AI chatbot for instant query resolution

7. **Admin Panel**
   - Instructor approval and management
   - Course review and moderation
   - User management and system analytics

## 2.2 User Characteristics
SkillPro is designed to cater to three primary user groups:
- **Students:** Learners who enroll in courses, complete quizzes, and earn certifications.
- **Instructors:** Subject matter experts who create, manage, and update course content.
- **Admins:** Platform moderators responsible for user and content management.

Users will have varied technical expertise, so the platform is designed with an intuitive UI to ensure ease of use across all skill levels.

## 2.3 Constraints
- The system must support concurrent access by thousands of users.
- Secure authentication must be implemented to protect user data.
- The payment gateway should comply with financial regulations.
- Content should be optimized for web and mobile platforms.
- The platform should support various file formats for course materials (PDF, DOCX, PPT, MP4, etc.).

## 2.4 Assumptions & Dependencies
- Users will have access to a stable internet connection.
- Payment gateway APIs (bKash, Nagad) will remain functional and updated.
- Instructors will provide accurate and quality content.
- The AI chatbot will have sufficient training data to handle user queries effectively.

## Operating Environment
The SkillPro platform will operate in the following environment:
- **Web-Based Application:** Accessible via modern web browsers (Chrome, Firefox, Edge, Safari).
- **Supported Devices:** Desktop, laptop, tablet, and mobile devices (Android & iOS).
- **Hosting Environment:** Deployed on Google Cloud Platform (GCP) for scalability and reliability.
- **Database:** Uses MySQL/PostgreSQL for structured data storage.
- **Programming Languages:** Backend in Python (FastAPI/Django), Frontend in React.js.
- **Security Protocols:** SSL/TLS encryption for data transmission, OAuth 2.0 for authentication.
- **Payment Integration:** Supports bKash, Nagad, and Stripe for transactions.

This setup ensures high performance, security, and accessibility across different platforms.



