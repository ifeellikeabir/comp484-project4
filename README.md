# Abir-X Giga Pet — Project 4

**Course:** COMP 484 – Web Development  
**Student:** Abir Islam

## Live Website

[Launch Project 4](https://ifeellikeabir.github.io/comp484-project4/)
## Submission Document

[Download Project 4 Report](Project4_Submission_Draft.docx)
## Project Description

Project 4 builds upon the Giga Pet application by using Chrome DevTools to analyze network requests, mobile responsiveness, website performance, and optimization opportunities.

The application uses HTML, CSS, JavaScript, jQuery, and JSON.

## Part 1: Network Analysis

- Inspected network requests using Chrome DevTools.
- Examined request headers, responses, and timing.
- Tested network performance using Slow 4G throttling.
- Analyzed resource domains and request initiators.
- Tested JSON data loading.
- Reviewed network filtering and resource loading.

## Part 2: Mobile Responsiveness

Used Chrome DevTools Device Mode to test the application on mobile screens.

Tested the following features:

- Give Treat
- Play
- Exercise
- Sleep
- Load Data

All five buttons worked during local testing.

## Part 3: Lighthouse Analysis

| Category | Mobile | Desktop |
|---|---:|---:|
| Performance | 69 | 85 |
| Accessibility | 95 | 95 |
| Best Practices | 96 | 96 |
| SEO | 90 | 90 |

### Desktop Performance Metrics

- First Contentful Paint: 0.5 seconds
- Largest Contentful Paint: 0.5 seconds
- Total Blocking Time: 350 milliseconds
- Cumulative Layout Shift: 0
- Speed Index: 0.5 seconds

### Optimization Opportunities

- Reduce unused JavaScript.
- Reduce unused CSS.
- Minify JavaScript.
- Reduce render-blocking requests.
- Reduce long main-thread tasks.

Browser extensions and stored browser data may have affected the Lighthouse results.

## Part 4: Performance Profiling

Recorded application interactions using the Chrome DevTools Performance panel.

Reviewed the following tools:

- Performance recording
- Bottom-Up
- Call Tree
- Event Log

### Performance Results

- Recording duration: 8.59 seconds
- Interaction to Next Paint: 46 milliseconds
- Cumulative Layout Shift: 0
- Scripting: 20 milliseconds
- Rendering: 16 milliseconds

## Part 5: Website Improvements

Updated the responsive CSS media query to improve the mobile layout.

Improvements included:

- Adjusted container width and padding.
- Reduced heading and text sizes.
- Resized the monkey character.
- Improved button sizing.
- Prevented text overflow.
- Improved mobile readability.

The updated application was tested locally, and all five buttons remained functional.

## Screenshot Evidence

All 38 screenshots are available in the [Screenshots Folder](screenshots/).

### Lighthouse

- [Mobile Lighthouse Report](screenshots/3A-lighthouse-mobile.png)
- [Desktop Lighthouse Report](screenshots/3A-lighthouse-desktop.png)
- [Performance Metrics](screenshots/3B-lighthouse-metrics.png)
- [Lighthouse Insights](screenshots/3C-lighthouse-insights.png)
- [Lighthouse Diagnostics](screenshots/3D-lighthouse-diagnostics.png)

### Performance Profiling

- [Performance Recording](screenshots/4A-performance-recording.png)
- [Bottom-Up Analysis](screenshots/4B-performance-bottom-up.png)
- [Call Tree Analysis](screenshots/4C-performance-call-tree.png)
- [Event Log](screenshots/4D-performance-event-log.png)

### Mobile Improvement

![Improved Mobile Layout](screenshots/5A-mobile-layout-fixed.png)

## Conclusion

This project demonstrated how Chrome DevTools can be used to analyze network activity, evaluate website performance, identify optimization opportunities, and improve mobile responsiveness. The Giga Pet application remained functional after the responsive layout improvements.