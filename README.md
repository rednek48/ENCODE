<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ENCODE — Design Studio</title>
    <meta name="description" content="ENCODE is an independent studio crafting brands, products, and the systems that connect them — bold ideas, shipped with quiet precision.">
    <meta name="theme-color" content="#0a0a0a">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Onest:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        html {
            font-size: 16px;
            -webkit-font-smoothing: antialiased;
        }
        body {
            background: #ffffff;
            color: #111111;
            font-family: 'Onest', sans-serif;
            overflow-x: hidden;
        }
        a {
            color: inherit;
            text-decoration: none;
        }
        button {
            font: inherit;
            color: inherit;
            background: none;
            border: none;
            cursor: pointer;
        }
        ul {
            list-style: none;
        }
        img {
            display: block;
        }
        .sr-only {
            position: absolute;
            width: 1px;
            height: 1px;
            padding: 0;
            margin: -1px;
            overflow: hidden;
            clip: rect(0, 0, 0, 0);
            white-space: nowrap;
            border: 0;
        }
        :focus-visible {
            outline: 2px solid #b15f2c;
            outline-offset: 2px;
        }
        @media (prefers-reduced-motion: reduce) {
            * {
                animation: none !important;
                transition: none !important;
            }
        }

        @media (max-width:1920px) {
            html {
                font-size: 0.833333vw;
            }
        }
        @media (max-width:1440px) {
            html {
                font-size: 1.111111vw;
            }
        }
        @media (max-width:1024px) {
            html {
                font-size: 1.5625vw;
            }
        }
        @media (max-width:640px) {
            html {
                font-size: 4.444444vw;
            }
        }

        .shell {
            max-width: 88rem;
            margin-inline: auto;
            padding-left: 1.25rem;
            padding-right: 1.25rem;
        }
        @media (min-width:640px) {
            .shell {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }

        .skip-link {
            position: fixed;
            left: 1rem;
            top: 1rem;
            z-index: 60;
            border-radius: .875rem;
            background: #0a0a0a;
            padding: .5rem 1rem;
            font-size: .875rem;
            color: #fff;
            transform: translateY(-120%);
            transition: transform .2s;
        }
        .skip-link:focus {
            transform: translateY(0);
        }

        .pill-btn {
            display: inline-flex;
            align-items: center;
            gap: .75rem;
            border-radius: 9999px;
            font-size: .875rem;
            font-weight: 500;
            cursor: pointer;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1);
        }
        .pill-btn:hover {
            transform: scale(1.04);
        }
        .pill-btn.dark {
            background: #0a0a0a;
            color: #fff;
        }
        .pill-btn.light {
            background: #f1f0ee;
            color: #111;
        }
        .pill-btn.outline {
            border: 1px solid #e6e5e2;
            background: transparent;
            color: #111;
        }
        .pill-btn.has-arrow {
            padding: .375rem .375rem .375rem 1.5rem;
        }
        .pill-btn.no-arrow {
            padding: .875rem 1.75rem;
        }
        .pill-btn .arrow-badge {
            width: 2.25rem;
            height: 2.25rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            font-size: 1rem;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1);
        }
        .pill-btn.dark .arrow-badge {
            background: #fff;
            color: #0a0a0a;
        }
        .pill-btn:not(.dark) .arrow-badge {
            background: #0a0a0a;
            color: #fff;
        }
        .pill-btn:hover .arrow-badge.arrow-right {
            transform: translate(3px, 0);
        }
        .pill-btn:hover .arrow-badge.arrow-up-right {
            transform: translate(2px, -2px);
        }

        .eyebrow {
            display: inline-flex;
            align-items: center;
            gap: .5rem;
            font-size: .875rem;
            font-weight: 500;
        }
        .eyebrow .dot {
            width: .375rem;
            height: .375rem;
            border-radius: 9999px;
            flex-shrink: 0;
        }
        .eyebrow.dark {
            color: rgba(17, 17, 17, .7);
        }
        .eyebrow.dark .dot {
            background: rgba(17, 17, 17, .5);
        }
        .eyebrow.light {
            color: rgba(255, 255, 255, .7);
        }
        .eyebrow.light .dot {
            background: rgba(255, 255, 255, .6);
        }

        .tag-chip {
            display: inline-flex;
            border: 1px solid rgba(255, 255, 255, .25);
            color: #fff;
            border-radius: 9999px;
            padding: .5rem 1rem;
            font-size: .875rem;
        }

        .line-reveal {
            overflow: hidden;
        }
        .line-reveal .line-inner {
            display: block;
            transform: translateY(100%);
            opacity: 0;
            transition: transform .9s cubic-bezier(.215, .61, .355, 1), opacity .9s cubic-bezier(.215, .61, .355, 1);
        }
        .line-reveal.revealed .line-inner {
            transform: translateY(0);
            opacity: 1;
        }

        .word-reveal .word {
            display: inline-block;
            transform: translateY(24px);
            opacity: 0;
            transition: transform .7s cubic-bezier(.165, .84, .44, 1), opacity .7s cubic-bezier(.165, .84, .44, 1);
        }
        .word-reveal.revealed .word {
            transform: translateY(0);
            opacity: 1;
        }

        .entrance-hidden {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity .8s cubic-bezier(.16, 1, .3, 1), transform .8s cubic-bezier(.16, 1, .3, 1);
        }
        .entrance-revealed {
            opacity: 1;
            transform: translateY(0);
        }

        #page-loader {
            position: fixed;
            inset: 0;
            z-index: 120;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 2rem;
            background: #0a0a0a;
            color: #fff;
            border-radius: 0 0 2rem 2rem;
            transition: transform .7s cubic-bezier(.22, 1, .36, 1);
        }
        #page-loader.exiting {
            transform: translateY(-100%);
        }
        #page-loader .loader-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.25rem;
            opacity: 1;
            transition: opacity .6s cubic-bezier(.16, 1, .3, 1), transform .6s cubic-bezier(.16, 1, .3, 1);
        }
        #page-loader.exiting .loader-content {
            opacity: 0;
            transform: translateY(-12px);
        }
        #page-loader .brand-row {
            display: flex;
            align-items: center;
            gap: .5rem;
            font-weight: 600;
            font-size: 1.5rem;
        }
        @media (min-width:640px) {
            #page-loader .brand-row {
                font-size: 1.875rem;
            }
        }
        #page-loader .brand-row .logo-mark {
            font-size: 1.875rem;
            color: #cf8047;
        }
        #page-loader .tagline {
            max-width: 24ch;
            font-size: .875rem;
            color: rgba(255, 255, 255, .55);
            text-align: center;
        }
        #page-loader .progress-block {
            width: min(22rem, 72vw);
            display: flex;
            flex-direction: column;
            gap: .75rem;
        }
        #page-loader .progress-track {
            height: 1px;
            background: rgba(255, 255, 255, .15);
            border-radius: 9999px;
            overflow: hidden;
        }
        #page-loader .progress-fill {
            height: 100%;
            background: #cf8047;
            width: 0%;
            transition: width .1s ease-out;
            border-radius: 9999px;
        }
        #page-loader .progress-info {
            display: flex;
            justify-content: space-between;
            font-size: .75rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .05em;
            color: rgba(255, 255, 255, .45);
        }
        #page-loader .progress-counter {
            color: rgba(255, 255, 255, .8);
            font-variant-numeric: tabular-nums;
        }

        #site-header {
            position: absolute;
            inset-inline: 0;
            top: 0;
            z-index: 50;
            opacity: 0;
            transform: translateY(-14px);
            transition: opacity .7s cubic-bezier(.22, 1, .36, 1), transform .7s cubic-bezier(.22, 1, .36, 1);
        }
        #site-header.visible {
            opacity: 1;
            transform: translateY(0);
        }
        #site-header .header-inner {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1.5rem;
            padding: 1.25rem;
        }
        @media (min-width:640px) {
            #site-header .header-inner {
                padding: 1.5rem 2rem;
            }
        }
        #site-header .brand-btn {
            display: flex;
            align-items: center;
            gap: .5rem;
            font-size: 1.125rem;
            font-weight: 600;
            letter-spacing: -.01em;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1);
        }
        #site-header .brand-btn:hover {
            transform: scale(1.04);
        }
        #site-header .brand-btn .logo-mark {
            font-size: 1.25rem;
            color: #b15f2c;
        }
        #site-header .primary-nav {
            display: none;
            gap: 2rem;
            font-size: .875rem;
            font-weight: 500;
        }
        @media (min-width:1024px) {
            #site-header .primary-nav {
                display: flex;
            }
        }
        #site-header .primary-nav button {
            transition: transform .35s cubic-bezier(.2, .8, .2, 1), opacity .35s cubic-bezier(.2, .8, .2, 1);
            opacity: .8;
        }
        #site-header .primary-nav button:hover {
            transform: translateY(-2px);
            opacity: 1;
        }
        #site-header .primary-nav button .caret {
            font-size: .75rem;
            opacity: .6;
            display: inline-block;
            margin-left: 2px;
        }
        #site-header .header-right {
            display: flex;
            align-items: center;
            gap: .75rem;
        }
        #site-header .clock-chip {
            display: none;
            border: 1px solid rgba(230, 229, 226, .8);
            background: rgba(255, 255, 255, .4);
            backdrop-filter: blur(4px);
            border-radius: .875rem;
            padding: .5rem .75rem;
            gap: .75rem;
            font-size: .75rem;
            color: rgba(17, 17, 17, .7);
            align-items: center;
        }
        @media (min-width:768px) {
            #site-header .clock-chip {
                display: flex;
            }
        }
        #site-header .clock-chip .clock-label {
            color: rgba(17, 17, 17, .45);
        }
        #site-header .clock-chip .clock-time {
            min-width: 3.5rem;
            font-variant-numeric: tabular-nums;
            font-weight: 500;
            color: #111;
        }
        #site-header .clock-chip .clock-sep {
            color: rgba(17, 17, 17, .3);
        }
        #site-header .clock-chip .clock-date {
            font-weight: 500;
        }
        #site-header .menu-btn {
            border: 1px solid rgba(230, 229, 226, .8);
            background: rgba(255, 255, 255, .4);
            backdrop-filter: blur(4px);
            border-radius: .875rem;
            transition: background .3s;
        }
        #site-header .menu-btn:hover {
            background: rgba(255, 255, 255, .7);
        }
        #site-header .menu-btn span {
            display: flex;
            align-items: center;
            gap: .5rem;
            padding: .5rem 1rem;
            font-size: .75rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .05em;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1);
        }
        #site-header .menu-btn:hover span {
            transform: scale(1.05);
        }
        #site-header .menu-btn .menu-icon {
            font-size: .875rem;
        }
        @media (max-width:639px) {
            #site-header .menu-btn .menu-word {
                display: none;
            }
        }

        #hero {
            position: relative;
            isolation: isolate;
            overflow: hidden;
            border-radius: 0 0 2rem 2rem;
            background: #c9c9c9;
            min-height: 100lvh;
        }
        #hero .hero-bg-img {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: 0;
        }
        #hero .liquid-canvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        #hero .hero-vignette {
            position: absolute;
            inset: 0;
            z-index: 2;
            pointer-events: none;
            background: linear-gradient(to bottom, rgba(255, 255, 255, .35), transparent, rgba(255, 255, 255, .35));
        }
        #hero .hero-watermark {
            pointer-events: none;
            position: absolute;
            inset-inline: 0;
            bottom: 7rem;
            z-index: 3;
            text-align: center;
            user-select: none;
            font-weight: 700;
            line-height: 1;
            font-size: 13rem;
            color: rgba(255, 255, 255, .4);
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 1s cubic-bezier(.12, .6, .4, 1), transform 1s cubic-bezier(.12, .6, .4, 1);
        }
        #hero .hero-watermark.revealed {
            opacity: .4;
            transform: translateY(0);
        }
        #hero .hero-content-grid {
            position: relative;
            z-index: 20;
            display: flex;
            flex-direction: column;
            gap: 2rem;
            padding: 7rem 1.25rem 5rem;
        }
        @media (min-width:640px) {
            #hero .hero-content-grid {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:1024px) {
            #hero .hero-content-grid {
                display: grid;
                min-height: 100lvh;
                grid-template-columns: repeat(12, 1fr);
                gap: 2.5rem;
                padding: 9rem 2rem 7rem;
            }
        }
        #hero .hero-left {
            display: flex;
            flex-direction: column;
            gap: 1.75rem;
        }
        @media (min-width:1024px) {
            #hero .hero-left {
                grid-column: span 7;
            }
        }
        #hero .hero-h1 {
            max-width: 18ch;
            font-size: 2.25rem;
            font-weight: 600;
            line-height: .98;
            letter-spacing: -.02em;
        }
        @media (min-width:640px) {
            #hero .hero-h1 {
                font-size: 3rem;
            }
        }
        @media (min-width:768px) {
            #hero .hero-h1 {
                font-size: 3.75rem;
            }
        }
        #hero .rating-row {
            display: flex;
            align-items: center;
            gap: .75rem;
        }
        #hero .rating-stars {
            color: #b15f2c;
            display: flex;
            gap: 2px;
            font-size: 1rem;
        }
        #hero .rating-text {
            font-size: .875rem;
            font-weight: 500;
            color: rgba(17, 17, 17, .7);
        }
        #hero .cta-row {
            display: flex;
            flex-wrap: wrap;
            gap: .75rem;
        }
        #hero .hero-right {
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            gap: 2rem;
        }
        @media (min-width:1024px) {
            #hero .hero-right {
                grid-column: span 5;
                align-items: flex-end;
            }
        }
        #hero .hero-card-wrap {
            width: 100%;
            max-width: 24rem;
        }
        @media (min-width:1024px) {
            #hero .hero-card-wrap {
                width: 19rem;
            }
        }
        #hero .hero-card {
            border-radius: 1.25rem;
            background: rgba(255, 255, 255, .7);
            padding: .5rem;
            box-shadow: 0 4px 20px rgba(0, 0, 0, .06);
            box-shadow: 0 4px 20px rgba(0, 0, 0, .06), 0 0 0 1px rgba(230, 229, 226, .7);
            backdrop-filter: blur(12px);
            cursor: pointer;
        }
        #hero .hero-card-inner {
            display: flex;
            gap: .5rem;
            border-radius: .875rem;
        }
        #hero .hero-card-tile {
            aspect-ratio: 1;
            width: 6rem;
            display: grid;
            place-items: center;
            border-radius: .875rem;
            background: #0a0a0a;
            font-size: 1.875rem;
            color: #fff;
            flex-shrink: 0;
        }
        #hero .hero-card-tile .logo-mark {
            color: #cf8047;
        }
        #hero .hero-card-panel {
            flex: 1;
            border-radius: .875rem;
            background: rgba(241, 240, 238, .7);
            padding: .75rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            min-width: 0;
        }
        #hero .hero-card-caption {
            font-size: .65rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .05em;
            color: rgba(17, 17, 17, .45);
        }
        #hero .hero-card-title {
            max-width: 8rem;
            font-size: .875rem;
            font-weight: 500;
            line-height: 1.35;
        }
        #hero .hero-card-bottom {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        #hero .hero-card-dots {
            display: flex;
            gap: .375rem;
        }
        #hero .hero-card-dot {
            height: .25rem;
            border-radius: 9999px;
            transition: all .3s;
        }
        #hero .hero-card-dot.active {
            width: 1rem;
            background: rgba(17, 17, 17, .7);
        }
        #hero .hero-card-dot:not(.active) {
            width: .375rem;
            background: rgba(17, 17, 17, .2);
        }
        #hero .hero-card-nav {
            display: flex;
            gap: .5rem;
        }
        #hero .hero-card-nav-btn {
            width: 1.75rem;
            height: 1.75rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            background: #fff;
            color: rgba(17, 17, 17, .7);
            box-shadow: 0 0 0 1px #e6e5e2;
            transition: color .2s;
        }
        #hero .hero-card-nav-btn:hover {
            color: #111;
        }
        #hero .hero-card-nav-btn.prev svg {
            transform: rotate(180deg);
        }
        #hero .hero-partners {
            width: 100%;
            max-width: 24rem;
        }
        @media (min-width:1024px) {
            #hero .hero-partners {
                width: 19rem;
            }
        }
        #hero .hero-partners-label {
            margin-bottom: .75rem;
            font-size: .75rem;
            font-weight: 500;
            color: rgba(17, 17, 17, .45);
            text-align: left;
        }
        @media (min-width:1024px) {
            #hero .hero-partners-label {
                text-align: right;
            }
        }
        #hero .hero-partners-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            column-gap: 1rem;
            row-gap: .75rem;
        }
        #hero .hero-partner-item {
            display: flex;
            align-items: center;
            gap: .375rem;
            font-size: .75rem;
            color: rgba(17, 17, 17, .7);
            transition: transform .35s cubic-bezier(.2, .8, .2, 1), opacity .35s cubic-bezier(.2, .8, .2, 1);
            opacity: .7;
        }
        #hero .hero-partner-item:hover {
            transform: translateY(-2px);
            opacity: 1;
        }
        #hero .hero-partner-item .partner-dot {
            font-size: .875rem;
            color: rgba(17, 17, 17, .4);
        }
        #hero .hero-status-bar {
            position: relative;
            z-index: 20;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: .75rem;
            border-top: 1px solid rgba(17, 17, 17, .1);
            padding: 1.25rem;
            font-size: .75rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .025em;
            color: rgba(17, 17, 17, .6);
        }
        @media (min-width:640px) {
            #hero .hero-status-bar {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        #hero .hero-status-center {
            display: none;
        }
        @media (min-width:640px) {
            #hero .hero-status-center {
                display: inline;
            }
        }
        #hero .hero-status-right {
            display: inline-flex;
            gap: .5rem;
            align-items: center;
        }

        #about {
            background: #fff;
        }
        #about .about-grid {
            display: grid;
            grid-template-columns: 1fr;
            align-items: center;
            gap: 3rem;
            padding: 5rem 1.25rem;
        }
        @media (min-width:640px) {
            #about .about-grid {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:1024px) {
            #about .about-grid {
                grid-template-columns: 1fr 1fr;
                padding-block: 7rem;
            }
        }
        #about .about-globe-block {
            position: relative;
            min-height: 14rem;
        }
        @media (min-width:1024px) {
            #about .about-globe-block {
                min-height: 20rem;
            }
        }
        #about .about-globe-icon {
            position: absolute;
            left: -1rem;
            top: 50%;
            transform: translateY(-50%);
            font-size: 12rem;
            color: rgba(17, 17, 17, .1);
        }
        @media (min-width:640px) {
            #about .about-globe-icon {
                font-size: 16rem;
            }
        }
        @media (min-width:1024px) {
            #about .about-globe-icon {
                left: -1.5rem;
                font-size: 20rem;
            }
        }
        #about .about-globe-info {
            position: relative;
            display: flex;
            align-items: center;
            gap: .75rem;
            font-size: .875rem;
            color: rgba(17, 17, 17, .7);
            margin-top: 2rem;
        }
        #about .about-globe-info .globe-sm {
            font-size: 1.5rem;
            color: #111;
            flex-shrink: 0;
        }
        #about .about-globe-info span {
            max-width: 14rem;
        }
        #about .about-right {
            display: flex;
            flex-direction: column;
            gap: 2.5rem;
        }
        #about .about-h2 {
            font-size: 1.5rem;
            font-weight: 500;
            line-height: 1.35;
            letter-spacing: -.01em;
        }
        @media (min-width:640px) {
            #about .about-h2 {
                font-size: 1.875rem;
            }
        }
        #about .about-h2 .muted {
            color: #8d8d8d;
        }
        #about .about-footer {
            display: flex;
            flex-wrap: wrap;
            align-items: flex-end;
            justify-content: space-between;
            gap: 1.5rem;
            border-top: 1px solid #e6e5e2;
            padding-top: 1.5rem;
        }
        #about .about-social-label {
            font-size: .875rem;
            color: rgba(17, 17, 17, .45);
            margin-bottom: .5rem;
        }
        #about .about-social-row {
            display: flex;
            gap: .5rem;
        }
        #about .about-social-chip {
            width: 2.25rem;
            height: 2.25rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            font-size: .875rem;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1);
        }
        #about .about-social-chip:hover {
            transform: scale(1.18);
        }
        #about .about-social-chip.twitter {
            background: #b15f2c;
            color: #fff;
        }
        #about .about-social-chip.other {
            background: #f1f0ee;
            color: rgba(17, 17, 17, .7);
        }

        #create-band {
            background: #fff;
        }
        #create-band .band-list {
            display: flex;
            flex-direction: column;
            gap: .75rem;
            padding: 2.5rem 1.25rem;
        }
        @media (min-width:640px) {
            #create-band .band-list {
                flex-direction: row;
                gap: 1rem;
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        #create-band .band-item {
            flex: 1;
        }
        #create-band .band-tile {
            display: grid;
            place-items: center;
            height: 6rem;
            border-radius: 9999px;
            font-size: 1.875rem;
            font-weight: 500;
            transition: transform .5s cubic-bezier(.2, .8, .2, 1);
            cursor: default;
        }
        @media (min-width:640px) {
            #create-band .band-tile {
                height: 10rem;
                font-size: 2.25rem;
            }
        }
        #create-band .band-tile:hover {
            transform: scale(1.03);
        }
        #create-band .band-tile.light {
            background: #f1f0ee;
            color: #111;
        }
        #create-band .band-tile.accent {
            background: linear-gradient(to bottom right, #cf8047, #97501f);
            color: #fff;
        }
        #create-band .band-tile.dark {
            background: #0a0a0a;
            color: #fff;
        }
        #create-band .band-tile.ghost {
            background: rgba(241, 240, 238, .6);
            color: rgba(17, 17, 17, .35);
        }
        #create-band .band-arrow {
            font-size: 2.25rem;
        }
        @media (min-width:640px) {
            #create-band .band-arrow {
                font-size: 3rem;
            }
        }

        #works {
            background: #fff;
        }
        #works .works-header {
            text-align: center;
            padding: 2.5rem 1.25rem 3rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
        }
        @media (min-width:640px) {
            #works .works-header {
                padding-left: 2rem;
                padding-right: 2rem;
                padding-bottom: 4rem;
            }
        }
        #works .works-eyebrow {
            display: inline-flex;
            align-items: center;
            gap: .5rem;
            font-size: .875rem;
            font-weight: 500;
            border: 1px solid #e6e5e2;
            border-radius: 9999px;
            padding: .375rem 1rem;
            color: rgba(17, 17, 17, .7);
        }
        #works .works-h2 {
            font-size: 2.25rem;
            font-weight: 600;
            letter-spacing: -.02em;
            width: fit-content;
        }
        @media (min-width:640px) {
            #works .works-h2 {
                font-size: 3rem;
            }
        }
        #works .works-cards {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.5rem;
            padding: 0 1.25rem 5rem;
        }
        @media (min-width:640px) {
            #works .works-cards {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:768px) {
            #works .works-cards {
                grid-template-columns: 1fr 1fr;
            }
        }
        @media (min-width:1024px) {
            #works .works-cards {
                padding-bottom: 7rem;
            }
        }
        #works .work-card {
            position: relative;
            min-height: 22rem;
            overflow: hidden;
            border-radius: 2rem;
            background: #0a0a0a;
            padding: 1.5rem;
            color: #fff;
            box-shadow: 0 0 0 1px rgba(255, 255, 255, .05);
            transition: transform .55s cubic-bezier(.16, 1, .3, 1);
            cursor: pointer;
            display: block;
        }
        @media (min-width:640px) {
            #works .work-card {
                min-height: 26rem;
                padding: 2rem;
            }
        }
        #works .work-card:hover {
            transform: translateY(-8px) scale(1.012);
        }
        #works .work-card-meta {
            display: flex;
            justify-content: space-between;
            font-size: .75rem;
            text-transform: uppercase;
            letter-spacing: .025em;
            color: rgba(255, 255, 255, .45);
            position: relative;
            z-index: 2;
        }
        #works .work-card-badge {
            width: 2.75rem;
            height: 2.75rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            background: rgba(255, 255, 255, .1);
            color: #fff;
            box-shadow: 0 0 0 1px rgba(255, 255, 255, .15);
            transition: transform .4s cubic-bezier(.2, .8, .2, 1);
            flex-shrink: 0;
        }
        #works .work-card:hover .work-card-badge {
            transform: rotate(45deg) scale(1.08);
        }
        #works .work-card-watermark {
            position: absolute;
            inset: 0;
            display: grid;
            place-items: center;
            pointer-events: none;
            z-index: 0;
            font-size: 4.5rem;
            color: rgba(255, 255, 255, .9);
        }
        #works .work-card-watermark .wm-r {
            font-size: .75rem;
            color: rgba(255, 255, 255, .6);
            vertical-align: super;
        }
        #works .work-card-bottom {
            position: absolute;
            inset-inline: 1.5rem;
            bottom: 1.5rem;
            z-index: 2;
        }
        @media (min-width:640px) {
            #works .work-card-bottom {
                inset-inline: 2rem;
                bottom: 2rem;
            }
        }
        #works .work-card-bottom h3 {
            font-size: 1.5rem;
            font-weight: 500;
            letter-spacing: -.01em;
        }
        @media (min-width:640px) {
            #works .work-card-bottom h3 {
                font-size: 1.875rem;
            }
        }
        #works .work-card-bottom p {
            margin-top: .5rem;
            max-width: 28rem;
            font-size: .875rem;
            color: rgba(255, 255, 255, .55);
        }
        #works .work-card-tags {
            margin-top: 1.25rem;
            display: flex;
            flex-wrap: wrap;
            gap: .5rem;
        }

        #services {
            background: #fff;
        }
        #services .services-inner {
            padding: 5rem 1.25rem;
        }
        @media (min-width:640px) {
            #services .services-inner {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:1024px) {
            #services .services-inner {
                padding-block: 7rem;
            }
        }
        #services .services-h2 {
            margin: 1.25rem 0 3rem;
            max-width: 16ch;
            font-size: 2.25rem;
            font-weight: 600;
            letter-spacing: -.02em;
        }
        @media (min-width:640px) {
            #services .services-h2 {
                margin-bottom: 3.5rem;
                font-size: 3rem;
            }
        }
        #services .service-row {
            display: flex;
            align-items: center;
            gap: 1rem;
            border-radius: 1.25rem;
            padding-block: 1.5rem;
            padding-left: 1.5rem;
            padding-right: 1.5rem;
            transition: background .55s cubic-bezier(.16, 1, .3, 1), padding .55s cubic-bezier(.16, 1, .3, 1);
            cursor: pointer;
            border-top: 1px solid #e6e5e2;
        }
        @media (min-width:640px) {
            #services .service-row {
                gap: 1.5rem;
                padding-block: 2rem;
            }
        }
        #services .service-row.first {
            border-top: none;
        }
        #services .service-row:hover {
            background: rgba(241, 240, 238, 1);
            padding-left: 2rem;
            padding-right: 1.25rem;
        }
        #services .service-idx {
            width: 1.75rem;
            font-size: .875rem;
            font-weight: 500;
            color: rgba(17, 17, 17, .4);
            flex-shrink: 0;
        }
        @media (min-width:640px) {
            #services .service-idx {
                width: 2.5rem;
            }
        }
        #services .service-title {
            flex: 1;
            font-size: 1.5rem;
            font-weight: 500;
            letter-spacing: -.01em;
        }
        @media (min-width:640px) {
            #services .service-title {
                font-size: 1.875rem;
            }
        }
        @media (min-width:768px) {
            #services .service-title {
                font-size: 2.25rem;
            }
        }
        #services .service-desc {
            display: none;
            max-width: 20rem;
            font-size: .875rem;
            color: rgba(17, 17, 17, .55);
        }
        @media (min-width:1024px) {
            #services .service-desc {
                display: block;
            }
        }
        #services .service-arrow-badge {
            width: 2.5rem;
            height: 2.5rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            background: #0a0a0a;
            color: #fff;
            flex-shrink: 0;
            transition: transform .4s cubic-bezier(.2, .8, .2, 1);
        }
        @media (min-width:640px) {
            #services .service-arrow-badge {
                width: 3rem;
                height: 3rem;
            }
        }
        #services .service-row:hover .service-arrow-badge {
            transform: translateX(5px);
        }

        #stats-section {
            background: #fff;
        }
        #stats-section .stats-inner {
            padding: 0 1.25rem 5rem;
        }
        @media (min-width:640px) {
            #stats-section .stats-inner {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:1024px) {
            #stats-section .stats-inner {
                padding-bottom: 7rem;
            }
        }
        #stats-section .stats-panel {
            border-radius: 2rem;
            background: #0a0a0a;
            padding: 3rem 1.5rem;
            color: #fff;
        }
        @media (min-width:640px) {
            #stats-section .stats-panel {
                padding: 4rem 2rem;
            }
        }
        @media (min-width:768px) {
            #stats-section .stats-panel {
                padding-inline: 4rem;
            }
        }
        #stats-section .stats-h2 {
            margin-top: 1rem;
            max-width: 20ch;
            font-size: 1.875rem;
            font-weight: 500;
            letter-spacing: -.01em;
        }
        @media (min-width:768px) {
            #stats-section .stats-h2 {
                font-size: 2.25rem;
            }
        }
        #stats-section .stats-grid {
            margin-top: 3.5rem;
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            column-gap: 2rem;
            row-gap: 3rem;
        }
        @media (min-width:1024px) {
            #stats-section .stats-grid {
                grid-template-columns: repeat(4, 1fr);
            }
        }
        #stats-section .stat-item .stat-number {
            font-size: 3rem;
            font-weight: 600;
            letter-spacing: -.02em;
            font-variant-numeric: tabular-nums;
        }
        @media (min-width:640px) {
            #stats-section .stat-item .stat-number {
                font-size: 3.75rem;
            }
        }
        @media (min-width:768px) {
            #stats-section .stat-item .stat-number {
                font-size: 4.5rem;
            }
        }
        #stats-section .stat-item .stat-label {
            margin-top: .75rem;
            font-size: .875rem;
            color: rgba(255, 255, 255, .55);
        }

        #site-footer {
            position: relative;
            overflow: hidden;
            border-radius: 2rem 2rem 0 0;
            background: #0a0a0a;
            color: #fff;
        }
        #site-footer .footer-inner {
            position: relative;
            z-index: 10;
            padding: 5rem 1.25rem 2.5rem;
        }
        @media (min-width:640px) {
            #site-footer .footer-inner {
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        @media (min-width:1024px) {
            #site-footer .footer-inner {
                padding-top: 6rem;
            }
        }
        #site-footer .footer-cta-row {
            display: flex;
            flex-direction: column;
            gap: 2rem;
            border-bottom: 1px solid rgba(255, 255, 255, .1);
            padding-bottom: 4rem;
        }
        @media (min-width:1024px) {
            #site-footer .footer-cta-row {
                flex-direction: row;
                align-items: flex-end;
                justify-content: space-between;
            }
        }
        #site-footer .footer-cta-h2 {
            max-width: 16ch;
            font-size: 2.25rem;
            font-weight: 600;
            letter-spacing: -.02em;
        }
        @media (min-width:640px) {
            #site-footer .footer-cta-h2 {
                font-size: 3rem;
            }
        }
        @media (min-width:768px) {
            #site-footer .footer-cta-h2 {
                font-size: 3.75rem;
            }
        }
        #site-footer .footer-cols {
            display: grid;
            grid-template-columns: 1fr;
            gap: 3rem;
            padding-block: 4rem;
        }
        @media (min-width:768px) {
            #site-footer .footer-cols {
                grid-template-columns: 1fr 1fr;
            }
        }
        @media (min-width:1024px) {
            #site-footer .footer-cols {
                grid-template-columns: 1.5fr 1fr 1fr 1fr;
            }
        }
        #site-footer .footer-brand {
            display: flex;
            align-items: center;
            gap: .5rem;
            font-size: 1.125rem;
            font-weight: 600;
            margin-bottom: .75rem;
        }
        #site-footer .footer-brand .logo-mark {
            font-size: 1.25rem;
        }
        #site-footer .footer-tagline {
            max-width: 20rem;
            font-size: .875rem;
            color: rgba(255, 255, 255, .55);
        }
        #site-footer .footer-col-title {
            font-size: .75rem;
            text-transform: uppercase;
            letter-spacing: .025em;
            color: rgba(255, 255, 255, .4);
            margin-bottom: 1rem;
        }
        #site-footer .footer-col ul {
            display: flex;
            flex-direction: column;
            gap: .625rem;
        }
        #site-footer .footer-col a {
            font-size: .875rem;
            display: inline-flex;
            transition: transform .35s cubic-bezier(.2, .8, .2, 1), opacity .35s cubic-bezier(.2, .8, .2, 1);
            opacity: .65;
        }
        #site-footer .footer-col a:hover {
            transform: translateX(4px);
            opacity: 1;
        }
        #site-footer .footer-legal {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
            border-top: 1px solid rgba(255, 255, 255, .1);
            padding-top: 2rem;
            font-size: .75rem;
            color: rgba(255, 255, 255, .45);
        }
        @media (min-width:640px) {
            #site-footer .footer-legal {
                flex-direction: row;
            }
        }
        #site-footer .footer-legal-links {
            display: flex;
            gap: 1.5rem;
        }
        #site-footer .footer-legal-links a {
            transition: transform .35s cubic-bezier(.2, .8, .2, 1), opacity .35s cubic-bezier(.2, .8, .2, 1);
            opacity: .7;
        }
        #site-footer .footer-legal-links a:hover {
            transform: translateX(3px);
            opacity: 1;
        }
        #site-footer .footer-watermark {
            position: absolute;
            inset-inline: 0;
            bottom: -1.5rem;
            z-index: 0;
            text-align: center;
            pointer-events: none;
            user-select: none;
            font-weight: 700;
            line-height: 1;
            font-size: 13rem;
            color: rgba(255, 255, 255, .05);
        }

        #nav-menu {
            position: fixed;
            inset: 0;
            z-index: 115;
            display: flex;
            flex-direction: column;
            background: #0a0a0a;
            color: #fff;
            opacity: 0;
            pointer-events: none;
            transition: opacity .5s cubic-bezier(.2, .8, .2, 1);
        }
        #nav-menu.open {
            opacity: 1;
            pointer-events: auto;
        }
        #nav-menu .nav-top-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 1.25rem;
        }
        @media (min-width:640px) {
            #nav-menu .nav-top-bar {
                padding: 1.5rem 2rem;
            }
        }
        #nav-menu .nav-brand {
            display: flex;
            align-items: center;
            gap: .5rem;
            font-size: 1.125rem;
            font-weight: 600;
        }
        #nav-menu .nav-brand .logo-mark {
            font-size: 1.25rem;
            color: #cf8047;
        }
        #nav-menu .nav-close-btn {
            display: inline-flex;
            gap: .5rem;
            border: 1px solid rgba(255, 255, 255, .15);
            border-radius: .875rem;
            padding: .5rem 1rem;
            font-size: .75rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .05em;
            color: rgba(255, 255, 255, .7);
            transition: border-color .3s, color .3s;
        }
        #nav-menu .nav-close-btn:hover {
            border-color: rgba(255, 255, 255, .4);
            color: #fff;
        }
        #nav-menu .nav-list-wrap {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            padding: 0 1.25rem;
        }
        @media (min-width:640px) {
            #nav-menu .nav-list-wrap {
                padding: 0 2rem;
            }
        }
        #nav-menu .nav-list {
            display: flex;
            flex-direction: column;
            gap: .25rem;
            max-width: 88rem;
            margin: 0 auto;
            width: 100%;
        }
        #nav-menu .nav-item {
            display: flex;
            gap: 1rem;
            padding-block: .5rem;
            text-align: left;
            font-size: 2.25rem;
            font-weight: 600;
            letter-spacing: -.02em;
            color: rgba(255, 255, 255, .7);
            transition: color .3s;
            transform: translateY(1rem);
            opacity: 0;
            transition: all .5s ease-out;
            cursor: pointer;
            background: none;
            border: none;
            width: 100%;
        }
        @media (min-width:640px) {
            #nav-menu .nav-item {
                font-size: 3.75rem;
            }
        }
        #nav-menu.open .nav-item {
            transform: translateY(0);
            opacity: 1;
        }
        #nav-menu .nav-item:hover {
            color: #fff;
        }
        #nav-menu .nav-item-idx {
            font-size: 1rem;
            font-weight: 400;
            color: rgba(255, 255, 255, .3);
            transition: color .3s;
            flex-shrink: 0;
            min-width: 1.5rem;
        }
        #nav-menu .nav-item:hover .nav-item-idx {
            color: #cf8047;
        }
        #nav-menu .nav-bottom-bar {
            display: flex;
            flex-direction: column;
            gap: .75rem;
            border-top: 1px solid rgba(255, 255, 255, .1);
            padding: 1.5rem 1.25rem;
            font-size: .75rem;
            text-transform: uppercase;
            letter-spacing: .025em;
            color: rgba(255, 255, 255, .45);
        }
        @media (min-width:640px) {
            #nav-menu .nav-bottom-bar {
                flex-direction: row;
                justify-content: space-between;
                padding-left: 2rem;
                padding-right: 2rem;
            }
        }
        #nav-menu .nav-bottom-cta {
            color: rgba(255, 255, 255, .7);
            transition: color .3s, text-decoration .3s;
            cursor: pointer;
            background: none;
            border: none;
            font: inherit;
            font-size: .75rem;
            text-transform: uppercase;
            letter-spacing: .025em;
        }
        #nav-menu .nav-bottom-cta:hover {
            color: #fff;
            text-decoration: underline;
        }

        #request-modal {
            position: fixed;
            inset: 0;
            z-index: 110;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            padding: 1rem;
            background: rgba(17, 17, 17, .3);
            backdrop-filter: blur(16px);
            opacity: 0;
            pointer-events: none;
            transition: opacity .5s cubic-bezier(.16, 1, .3, 1);
        }
        @media (min-width:640px) {
            #request-modal {
                align-items: center;
            }
        }
        #request-modal.open {
            opacity: 1;
            pointer-events: auto;
        }
        #request-modal .modal-panel {
            position: relative;
            width: 100%;
            max-width: 32rem;
            overflow: hidden;
            border-radius: 2rem;
            background: #fff;
            padding: 1.5rem;
            box-shadow: 0 8px 40px rgba(0, 0, 0, .15);
            box-shadow: 0 8px 40px rgba(0, 0, 0, .15), 0 0 0 1px #e6e5e2;
            transform: translateY(28px);
            transition: transform .5s cubic-bezier(.16, 1, .3, 1);
        }
        @media (min-width:640px) {
            #request-modal .modal-panel {
                padding: 2rem;
            }
        }
        #request-modal.open .modal-panel {
            transform: translateY(0);
        }
        #request-modal .modal-close {
            position: absolute;
            right: 1rem;
            top: 1rem;
            width: 2.25rem;
            height: 2.25rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            background: #f1f0ee;
            color: rgba(17, 17, 17, .6);
            transition: background .2s, color .2s;
            z-index: 2;
        }
        #request-modal .modal-close:hover {
            background: #e3e2df;
            color: #111;
        }
        #request-modal .modal-heading-block {
            margin-bottom: 1.5rem;
        }
        #request-modal .modal-eyebrow {
            display: inline-flex;
            gap: .5rem;
            font-size: .875rem;
            font-weight: 500;
            color: rgba(17, 17, 17, .6);
            align-items: center;
            margin-bottom: .375rem;
        }
        #request-modal .modal-eyebrow .dot {
            width: .375rem;
            height: .375rem;
            border-radius: 9999px;
            background: #b15f2c;
        }
        #request-modal .modal-h2 {
            font-size: 1.5rem;
            font-weight: 600;
            letter-spacing: -.01em;
        }
        @media (min-width:640px) {
            #request-modal .modal-h2 {
                font-size: 1.875rem;
            }
        }
        #request-modal .modal-form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }
        #request-modal .modal-field-label {
            display: block;
            font-size: .75rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: .025em;
            color: rgba(17, 17, 17, .5);
            margin-bottom: .375rem;
        }
        #request-modal .modal-field {
            width: 100%;
            border: 1px solid #e6e5e2;
            background: rgba(241, 240, 238, .5);
            border-radius: .875rem;
            padding: .75rem 1rem;
            font-size: .875rem;
            outline: none;
            transition: border-color .2s, background .2s;
            font-family: inherit;
        }
        #request-modal .modal-field:focus {
            border-color: rgba(17, 17, 17, .3);
            background: #fff;
        }
        #request-modal textarea.modal-field {
            resize: none;
            min-height: 6rem;
        }
        #request-modal .modal-bottom-row {
            margin-top: .5rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
        }
        #request-modal .modal-note {
            font-size: .75rem;
            color: rgba(17, 17, 17, .45);
        }
        #request-modal .modal-success {
            display: none;
            flex-direction: column;
            align-items: center;
            text-align: center;
            padding-block: 2rem;
            gap: 1rem;
        }
        #request-modal .modal-success.show {
            display: flex;
        }
        #request-modal .modal-success-badge {
            width: 3.5rem;
            height: 3.5rem;
            display: grid;
            place-items: center;
            border-radius: 9999px;
            background: #0a0a0a;
            color: #cf8047;
            font-size: 1.5rem;
        }
        #request-modal .modal-success-h2 {
            font-size: 1.5rem;
            font-weight: 600;
        }
        #request-modal .modal-success-msg {
            max-width: 32ch;
            font-size: .875rem;
            color: rgba(17, 17, 17, .6);
        }

        @media (hover:none) {
            .pill-btn:hover {
                transform: none;
            }
            .pill-btn:hover .arrow-badge.arrow-right {
                transform: none;
            }
            .pill-btn:hover .arrow-badge.arrow-up-right {
                transform: none;
            }
            #works .work-card:hover {
                transform: none;
            }
            #works .work-card:hover .work-card-badge {
                transform: none;
            }
            #services .service-row:hover .service-arrow-badge {
                transform: none;
            }
            #services .service-row:hover {
                padding-left: 1.5rem;
                padding-right: 1.5rem;
                background: transparent;
            }
            #create-band .band-tile:hover {
                transform: none;
            }
            #site-header .brand-btn:hover {
                transform: none;
            }
            #site-header .primary-nav button:hover {
                transform: none;
            }
            #site-header .menu-btn:hover span {
                transform: none;
            }
            #hero .hero-partner-item:hover {
                transform: none;
            }
            #about .about-social-chip:hover {
                transform: none;
            }
            #site-footer .footer-col a:hover {
                transform: none;
            }
            #site-footer .footer-legal-links a:hover {
                transform: none;
            }
        }
    </style>
</head>
<body>
    <a href="#main" class="skip-link">Skip to content</a>

    <div id="page-loader" role="status" aria-label="Loading">
        <div class="loader-content">
            <div class="brand-row">
                <svg class="logo-mark" width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                ENCODE
            </div>
            <p class="tagline">Bold ideas, shipped with quiet precision.</p>
        </div>
        <div class="progress-block">
            <div class="progress-track"><div class="progress-fill" id="loader-fill"></div></div>
            <div class="progress-info"><span>Loading</span><span class="progress-counter" id="loader-counter">000</span></div>
        </div>
    </div>

    <header id="site-header">
        <div class="shell header-inner">
            <button class="brand-btn" onclick="scrollToSection('home')" aria-label="ENCODE home">
                <svg class="logo-mark" width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                ENCODE
            </button>
            <nav class="primary-nav" aria-label="Primary navigation">
                <ul style="display:flex;gap:2rem;">
                    <li><button aria-current="page" onclick="scrollToSection('home')">Home</button></li>
                    <li><button onclick="scrollToSection('works')">Work</button></li>
                    <li><button onclick="scrollToSection('services')">Services <span class="caret">▾</span></button></li>
                    <li><button onclick="scrollToSection('about')">Studio</button></li>
                    <li><button onclick="scrollToSection('careers')">Careers</button></li>
                    <li><button onclick="openRequestModal()">Contact</button></li>
                </ul>
            </nav>
            <div class="header-right">
                <div class="clock-chip">
                    <span class="clock-label">Local time</span>
                    <span class="clock-time" id="clock-time">9:41am</span>
                    <span class="clock-sep">•</span>
                    <span class="clock-date" id="clock-date">12 March, 2025</span>
                </div>
                <button class="menu-btn" onclick="openNavMenu()" aria-label="Open menu">
                    <span>
                        <svg class="menu-icon" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="6" x2="20" y2="6"/><line x1="4" y1="12" x2="20" y2="12"/><line x1="4" y1="18" x2="20" y2="18"/></svg>
                        <span class="menu-word">Menu</span>
                    </span>
                </button>
            </div>
        </div>
    </header>

    <main id="main">
        <section id="home">
            <div id="hero">
                <img class="hero-bg-img" src="https://api.getlayers.ai/storage/v1/object/public/public/assets/lumora-e8b711fc68/hero/after.jpg" alt="" id="hero-base-img">
                <canvas class="liquid-canvas" id="liquid-canvas" aria-hidden="true"></canvas>
                <div class="hero-vignette"></div>
                <div class="hero-watermark" id="hero-watermark">ENCODE</div>
                <div class="shell hero-content-grid">
                    <div class="hero-left">
                        <div class="entrance-hidden" data-entrance-delay="200">
                            <span class="eyebrow dark"><span class="dot"></span> Design Studio</span>
                        </div>
                        <h1 class="hero-h1 line-reveal" id="hero-h1" data-entrance-delay="250">
                            <span class="line-inner">Bold ideas,</span><br>
                            <span class="line-inner">shipped with</span><br>
                            <span class="line-inner">quiet precision</span>
                        </h1>
                        <div class="rating-row entrance-hidden" data-entrance-delay="650">
                            <span class="rating-stars">
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.9l-5.8 3.05 1.1-6.46-4.69-4.58 6.49-.94L12 2.5z"/></svg>
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.9l-5.8 3.05 1.1-6.46-4.69-4.58 6.49-.94L12 2.5z"/></svg>
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.9l-5.8 3.05 1.1-6.46-4.69-4.58 6.49-.94L12 2.5z"/></svg>
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.9l-5.8 3.05 1.1-6.46-4.69-4.58 6.49-.94L12 2.5z"/></svg>
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.9l-5.8 3.05 1.1-6.46-4.69-4.58 6.49-.94L12 2.5z"/></svg>
                            </span>
                            <span class="rating-text">200+ brands shipped</span>
                        </div>
                        <div class="cta-row entrance-hidden" data-entrance-delay="750">
                            <button class="pill-btn dark has-arrow" onclick="openRequestModal()">
                                Let's Talk
                                <span class="arrow-badge arrow-right">
                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
                                </span>
                            </button>
                            <button class="pill-btn outline no-arrow" onclick="scrollToSection('works')">View Work</button>
                        </div>
                    </div>
                    <div class="hero-right">
                        <div class="hero-card-wrap entrance-hidden" data-entrance-delay="400">
                            <div class="hero-card" id="hero-carousel-card" onclick="advanceCarousel(1)">
                                <div class="hero-card-inner">
                                    <div class="hero-card-tile">
                                        <svg class="logo-mark" width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                                    </div>
                                    <div class="hero-card-panel">
                                        <div style="position:relative;min-height:3.25rem;">
                                            <span class="hero-card-caption" id="carousel-caption">Conversion design</span>
                                            <span class="hero-card-title" id="carousel-title" style="display:block;">Crafted to convert.</span>
                                        </div>
                                        <div class="hero-card-bottom">
                                            <div class="hero-card-dots" id="carousel-dots">
                                                <span class="hero-card-dot active"></span>
                                                <span class="hero-card-dot"></span>
                                                <span class="hero-card-dot"></span>
                                            </div>
                                            <div class="hero-card-nav">
                                                <button class="hero-card-nav-btn prev" onclick="event.stopPropagation();advanceCarousel(-1)" aria-label="Previous">
                                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
                                                </button>
                                                <button class="hero-card-nav-btn next" onclick="event.stopPropagation();advanceCarousel(1)" aria-label="Next">
                                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
                                                </button>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="hero-partners entrance-hidden" data-entrance-delay="550">
                            <p class="hero-partners-label">Trusted by</p>
                            <div class="hero-partners-grid">
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Kaido</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Northpeak</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Vellum</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Orbit</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Brightline</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Cobalt</span>
                                <span class="hero-partner-item"><svg class="partner-dot" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg> Mesa</span>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="shell hero-status-bar entrance-hidden" data-entrance-delay="900" style="opacity:0;transition:opacity .8s cubic-bezier(.16,1,.3,1);">
                    <span>Working since 2014</span>
                    <span class="hero-status-center">Remote-first, worldwide</span>
                    <span class="hero-status-right">Scroll to explore ↓</span>
                </div>
            </div>
        </section>

        <section id="about">
            <div class="shell about-grid">
                <div class="about-globe-block">
                    <svg class="about-globe-icon" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="0.6"><circle cx="12" cy="12" r="9.25"/><path d="M12 2.75c2.6 2.3 4 5.8 4 9.25s-1.4 6.95-4 9.25c-2.6-2.3-4-5.8-4-9.25s1.4-6.95 4-9.25zM2.75 12h18.5"/></svg>
                    <span class="eyebrow dark" style="position:relative;"><span class="dot"></span> The Studio</span>
                    <div class="about-globe-info entrance-hidden">
                        <svg class="globe-sm" width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><circle cx="12" cy="12" r="9.25"/><path d="M12 2.75c2.6 2.3 4 5.8 4 9.25s-1.4 6.95-4 9.25c-2.6-2.3-4-5.8-4-9.25s1.4-6.95 4-9.25zM2.75 12h18.5"/></svg>
                        <span>A distributed team building across every time zone.</span>
                    </div>
                </div>
                <div class="about-right">
                    <h2 class="about-h2 word-reveal" id="about-h2">
                        We partner with ambitious teams to ship <span class="muted">digital products, brand systems, and the strategy that holds them together.</span>
                    </h2>
                    <div class="about-footer entrance-hidden">
                        <div>
                            <p class="about-social-label">Find us online</p>
                            <div class="about-social-row">
                                <a href="#" class="about-social-chip twitter" aria-label="X / Twitter">
                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="4" x2="20" y2="20"/><line x1="20" y1="4" x2="4" y2="20"/></svg>
                                </a>
                                <a href="#" class="about-social-chip other" aria-label="Behance">
                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg>
                                </a>
                                <a href="#" class="about-social-chip other" aria-label="Dribbble">
                                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3.2" fill="currentColor"/></svg>
                                </a>
                            </div>
                        </div>
                        <button class="pill-btn outline no-arrow" onclick="scrollToSection('about')">About Us</button>
                    </div>
                </div>
            </div>
        </section>

        <section id="create-band">
            <ul class="shell band-list">
                <li class="band-item entrance-hidden" data-entrance-delay="0"><div class="band-tile light">We</div></li>
                <li class="band-item entrance-hidden" data-entrance-delay="120"><div class="band-tile accent">Build</div></li>
                <li class="band-item entrance-hidden" data-entrance-delay="240"><div class="band-tile dark band-arrow">
                    <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
                </div></li>
                <li class="band-item entrance-hidden" data-entrance-delay="360"><div class="band-tile ghost">Better</div></li>
            </ul>
        </section>

        <section id="works">
            <div class="shell">
                <div class="works-header entrance-hidden">
                    <span class="works-eyebrow">Portfolio</span>
                    <h2 class="works-h2 line-reveal" id="works-h2"><span class="line-inner">Selected Work</span></h2>
                </div>
                <ul class="works-cards" id="works-cards-list">
                    <li class="entrance-hidden" data-entrance-delay="0">
                        <a class="work-card" href="#">
                            <div class="work-card-meta"><span>Branding — 2025</span><span class="work-card-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span></div>
                            <div class="work-card-watermark"><svg width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg><sup class="wm-r">®</sup></div>
                            <div class="work-card-bottom">
                                <h3>Aster Labs</h3>
                                <p>A complete identity and go-to-market system for a fast-moving research startup.</p>
                                <div class="work-card-tags"><span class="tag-chip">Branding</span><span class="tag-chip">Strategy</span><span class="tag-chip">Design</span></div>
                            </div>
                        </a>
                    </li>
                    <li class="entrance-hidden" data-entrance-delay="90">
                        <a class="work-card" href="#">
                            <div class="work-card-meta"><span>Product — 2024</span><span class="work-card-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span></div>
                            <div class="work-card-watermark"><svg width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg><sup class="wm-r">®</sup></div>
                            <div class="work-card-bottom">
                                <h3>Nova Finance</h3>
                                <p>A finance platform reimagined — clear data, calm interfaces, and effortless flows.</p>
                                <div class="work-card-tags"><span class="tag-chip">Product Design</span><span class="tag-chip">Web App</span><span class="tag-chip">QA</span></div>
                            </div>
                        </a>
                    </li>
                    <li class="entrance-hidden" data-entrance-delay="180">
                        <a class="work-card" href="#">
                            <div class="work-card-meta"><span>Identity — 2023</span><span class="work-card-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span></div>
                            <div class="work-card-watermark"><svg width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg><sup class="wm-r">®</sup></div>
                            <div class="work-card-bottom">
                                <h3>Helio Studio</h3>
                                <p>A bold visual identity and art direction system built to scale across every surface.</p>
                                <div class="work-card-tags"><span class="tag-chip">Brand Identity</span><span class="tag-chip">Art Direction</span></div>
                            </div>
                        </a>
                    </li>
                    <li class="entrance-hidden" data-entrance-delay="270">
                        <a class="work-card" href="#">
                            <div class="work-card-meta"><span>Mobile — 2023</span><span class="work-card-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span></div>
                            <div class="work-card-watermark"><svg width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg><sup class="wm-r">®</sup></div>
                            <div class="work-card-bottom">
                                <h3>Pulse Health</h3>
                                <p>A wellness app grounded in research, shipped end to end from concept to release.</p>
                                <div class="work-card-tags"><span class="tag-chip">Mobile App</span><span class="tag-chip">UX Research</span><span class="tag-chip">Development</span></div>
                            </div>
                        </a>
                    </li>
                </ul>
            </div>
        </section>

        <section id="services">
            <div class="shell services-inner">
                <span class="eyebrow dark entrance-hidden"><span class="dot"></span> Services</span>
                <h2 class="services-h2 line-reveal" id="services-h2"><span class="line-inner">What we do best</span></h2>
                <ul>
                    <li class="entrance-hidden" data-entrance-delay="0"><a class="service-row first" href="#">
                        <span class="service-idx">01</span>
                        <h3 class="service-title">Software Development</h3>
                        <p class="service-desc">Scalable web & mobile products built to last.</p>
                        <span class="service-arrow-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>
                    </a></li>
                    <li class="entrance-hidden" data-entrance-delay="80"><a class="service-row" href="#">
                        <span class="service-idx">02</span>
                        <h3 class="service-title">Product Design</h3>
                        <p class="service-desc">Interfaces that feel effortless and look sharp.</p>
                        <span class="service-arrow-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>
                    </a></li>
                    <li class="entrance-hidden" data-entrance-delay="160"><a class="service-row" href="#">
                        <span class="service-idx">03</span>
                        <h3 class="service-title">Quality Assurance</h3>
                        <p class="service-desc">Rigorous testing for flawless, confident releases.</p>
                        <span class="service-arrow-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>
                    </a></li>
                    <li class="entrance-hidden" data-entrance-delay="240"><a class="service-row" href="#">
                        <span class="service-idx">04</span>
                        <h3 class="service-title">Consulting</h3>
                        <p class="service-desc">Strategy and direction for ambitious teams.</p>
                        <span class="service-arrow-badge"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>
                    </a></li>
                </ul>
            </div>
        </section>

        <section id="stats-section">
            <div class="shell stats-inner">
                <div class="stats-panel entrance-hidden" data-entrance-delay="0" id="stats-panel">
                    <span class="eyebrow light"><span class="dot"></span> By the numbers</span>
                    <h2 class="stats-h2 line-reveal" id="stats-h2"><span class="line-inner">Proof in the work, not the words.</span></h2>
                    <ul class="stats-grid">
                        <li class="entrance-hidden stat-item" data-entrance-delay="0">
                            <div class="stat-number"><span id="stat-1">0</span>+</div>
                            <p class="stat-label">Projects delivered</p>
                        </li>
                        <li class="entrance-hidden stat-item" data-entrance-delay="90">
                            <div class="stat-number"><span id="stat-2">0</span>%</div>
                            <p class="stat-label">Client retention</p>
                        </li>
                        <li class="entrance-hidden stat-item" data-entrance-delay="180">
                            <div class="stat-number"><span id="stat-3">0</span></div>
                            <p class="stat-label">Years of craft</p>
                        </li>
                        <li class="entrance-hidden stat-item" data-entrance-delay="270">
                            <div class="stat-number"><span id="stat-4">0</span>+</div>
                            <p class="stat-label">Team members</p>
                        </li>
                    </ul>
                </div>
            </div>
        </section>
    </main>

    <footer id="site-footer">
        <div class="shell footer-inner">
            <div class="footer-cta-row">
                <h2 class="footer-cta-h2 line-reveal" id="footer-cta-h2">
                    <span class="line-inner">Have a project in mind?</span><br>
                    <span class="line-inner">Let's get to work.</span>
                </h2>
                <button class="pill-btn light has-arrow" onclick="openRequestModal()">
                    Start a project
                    <span class="arrow-badge arrow-up-right">
                        <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg>
                    </span>
                </button>
            </div>
            <div class="footer-cols">
                <div>
                    <div class="footer-brand">
                        <svg class="logo-mark" width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                        ENCODE
                    </div>
                    <p class="footer-tagline">An independent studio crafting brands, products, and the systems that connect them.</p>
                </div>
                <div class="footer-col">
                    <p class="footer-col-title">Company</p>
                    <ul>
                        <li><a href="#about">About</a></li>
                        <li><a href="#careers">Careers</a></li>
                        <li><a href="#partners">Partners</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <p class="footer-col-title">Services</p>
                    <ul>
                        <li><a href="#development">Development</a></li>
                        <li><a href="#design">Design</a></li>
                        <li><a href="#qa">Quality Assurance</a></li>
                        <li><a href="#consulting">Consulting</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <p class="footer-col-title">Social</p>
                    <ul>
                        <li><a href="#">X / Twitter</a></li>
                        <li><a href="#">Behance</a></li>
                        <li><a href="#">Dribbble</a></li>
                        <li><a href="#">LinkedIn</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-legal">
                <span>© 2025 ENCODE Studio. All rights reserved.</span>
                <div class="footer-legal-links">
                    <a href="#privacy">Privacy</a>
                    <a href="#terms">Terms</a>
                </div>
            </div>
        </div>
        <div class="footer-watermark">ENCODE</div>
    </footer>

    <div id="nav-menu" role="dialog" aria-modal="true" aria-label="Navigation menu">
        <div class="shell nav-top-bar">
            <span class="nav-brand">
                <svg class="logo-mark" width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                ENCODE
            </span>
            <button class="nav-close-btn" onclick="closeNavMenu()">
                <svg width=".875em" height=".875em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="4" x2="20" y2="20"/><line x1="20" y1="4" x2="4" y2="20"/></svg>
                Close
            </button>
        </div>
        <div class="nav-list-wrap">
            <ul class="nav-list" id="nav-list">
                <li><button class="nav-item" style="transition-delay:80ms" onclick="navClick('home')"><span class="nav-item-idx">01</span> Home</button></li>
                <li><button class="nav-item" style="transition-delay:125ms" onclick="navClick('works')"><span class="nav-item-idx">02</span> Work</button></li>
                <li><button class="nav-item" style="transition-delay:170ms" onclick="navClick('services')"><span class="nav-item-idx">03</span> Services</button></li>
                <li><button class="nav-item" style="transition-delay:215ms" onclick="navClick('about')"><span class="nav-item-idx">04</span> Studio</button></li>
                <li><button class="nav-item" style="transition-delay:260ms" onclick="navClick('careers')"><span class="nav-item-idx">05</span> Careers</button></li>
                <li><button class="nav-item" style="transition-delay:305ms" onclick="navClick('contact')"><span class="nav-item-idx">06</span> Contact</button></li>
            </ul>
        </div>
        <div class="shell nav-bottom-bar">
            <span>Local time — <span id="nav-clock-time">9:41am</span></span>
            <button class="nav-bottom-cta" onclick="navClick('contact')">Start a project →</button>
        </div>
    </div>

    <div id="request-modal" role="dialog" aria-modal="true" aria-label="Project request form">
        <div class="modal-panel" onclick="event.stopPropagation()">
            <button class="modal-close" onclick="closeRequestModal()" aria-label="Close">
                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="4" x2="20" y2="20"/><line x1="20" y1="4" x2="4" y2="20"/></svg>
            </button>
            <div id="modal-form-state">
                <div class="modal-heading-block">
                    <span class="modal-eyebrow"><span class="dot"></span> Start a project</span>
                    <h2 class="modal-h2">Tell us what you're building.</h2>
                </div>
                <form class="modal-form" id="modal-form" onsubmit="handleModalSubmit(event)">
                    <label><span class="modal-field-label">Name</span><input type="text" class="modal-field" placeholder="Your name" required></label>
                    <label><span class="modal-field-label">Email</span><input type="email" class="modal-field" placeholder="you@company.com" required></label>
                    <label><span class="modal-field-label">Project</span><textarea class="modal-field" rows="4" placeholder="A few words about your project, timeline, and budget." required></textarea></label>
                    <div class="modal-bottom-row">
                        <span class="modal-note">We reply within one business day.</span>
                        <button type="submit" class="pill-btn dark has-arrow" id="modal-submit-btn">
                            Send request
                            <span class="arrow-badge arrow-up-right">
                                <svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg>
                            </span>
                        </button>
                    </div>
                </form>
            </div>
            <div class="modal-success" id="modal-success-state">
                <div class="modal-success-badge">
                    <svg width="1em" height="1em" viewBox="0 0 48 48" fill="currentColor"><path d="M24 2c2.2 13.8 7.9 19.6 22 22-14.1 2.4-19.8 8.2-22 22-2.2-13.8-7.9-19.6-22-22 14.1-2.4 19.8-8.2 22-22Z"/></svg>
                </div>
                <h2 class="modal-success-h2">Request received</h2>
                <p class="modal-success-msg">Thanks for reaching out — we'll get back to you within one business day.</p>
                <button class="pill-btn dark no-arrow" onclick="closeRequestModal()">Close</button>
            </div>
        </div>
    </div>

    <script type="importmap">
        {"imports":{"lenis":"https://unpkg.com/lenis@1.3.23/dist/lenis.mjs"}}
    </script>
    <script type="module">
        import Lenis from 'lenis';

        window.scrollTo(0, 0);
        const lenis = new Lenis({ smoothWheel: true });
        function raf(t) { lenis.raf(t);
            requestAnimationFrame(raf); }
        requestAnimationFrame(raf);

        let scrollEnabled = true;
        const htmlEl = document.documentElement;

        function stopScroll() {
            scrollEnabled = false;
            lenis.stop();
            htmlEl.style.position = 'relative';
            htmlEl.style.overflow = 'hidden';
            htmlEl.style.height = '100%';
        }

        function startScroll() {
            scrollEnabled = true;
            lenis.start();
            htmlEl.style.removeProperty('position');
            htmlEl.style.removeProperty('overflow');
            htmlEl.style.removeProperty('height');
        }

        window.scrollToSection = function(id) {
            const el = document.getElementById(id);
            if (!el) return;
            const top = el.getBoundingClientRect().top + window.pageYOffset;
            const wasEnabled = scrollEnabled;
            if (wasEnabled) { lenis.stop();
                htmlEl.style.overflow = 'hidden'; }
            setTimeout(() => {
                window.scrollTo({ top, behavior: 'smooth' });
                setTimeout(() => {
                    if (wasEnabled) { lenis.start();
                        htmlEl.style.removeProperty('overflow'); }
                }, 100);
            }, 50);
        };

        function applyAdaptiveGrid() {
            const FONT_BASE = 16,
                baseWidth = 1920,
                coef = 0.6666;
            const w = window.innerWidth;
            const widthReduction = ((baseWidth - w) / baseWidth) * 100;
            const size = FONT_BASE - (FONT_BASE * (widthReduction * coef)) / 100;
            if (size > FONT_BASE) document.documentElement.style.fontSize = size + 'px';
            else document.documentElement.style.removeProperty('font-size');
        }
        applyAdaptiveGrid();
        addEventListener('resize', applyAdaptiveGrid);

        let introReady = false;
        const FILL_MS = 1300;
        const loader = document.getElementById('page-loader');
        const loaderFill = document.getElementById('loader-fill');
        const loaderCounter = document.getElementById('loader-counter');

        function easeInOutCubic(t) { return t < .5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2; }

        const loaderStart = performance.now();

        function animateLoader(now) {
            const elapsed = now - loaderStart;
            const rawT = Math.min(elapsed / FILL_MS, 1);
            const eased = easeInOutCubic(rawT);
            const progress = Math.round(eased * 100);
            loaderFill.style.width = progress + '%';
            loaderCounter.textContent = String(progress).padStart(3, '0');
            if (rawT < 1) {
                requestAnimationFrame(animateLoader);
            } else {
                loader.classList.add('exiting');
                setTimeout(() => {
                    introReady = true;
                    startScroll();
                    revealHeroElements();
                    loader.addEventListener('transitionend', function h() {
                        loader.removeEventListener('transitionend', h);
                        if (loader.parentNode) loader.remove();
                    }, { once: true });
                }, 700);
            }
        }
        stopScroll();
        requestAnimationFrame(animateLoader);

        function revealHeroElements() {
            document.getElementById('site-header').classList.add('visible');
            document.getElementById('hero-watermark').classList.add('revealed');
            document.querySelectorAll('#hero .entrance-hidden').forEach(el => {
                const delay = parseInt(el.getAttribute('data-entrance-delay') || '0');
                setTimeout(() => el.classList.add('entrance-revealed'), delay);
            });
            const heroH1 = document.getElementById('hero-h1');
            if (heroH1) {
                setTimeout(() => {
                    heroH1.querySelectorAll('.line-inner').forEach((span, i) => {
                        span.style.transitionDelay = (i * 120) + 'ms';
                    });
                    heroH1.classList.add('revealed');
                }, 250);
            }
            const statusBar = document.querySelector('#hero .hero-status-bar');
            if (statusBar) {
                setTimeout(() => { statusBar.style.opacity = '1'; }, 900);
            }
        }

        const clockTime = document.getElementById('clock-time');
        const clockDate = document.getElementById('clock-date');
        const navClockTime = document.getElementById('nav-clock-time');

        function updateClock() {
            const now = new Date();
            const hours = now.getHours();
            const mins = String(now.getMinutes()).padStart(2, '0');
            const h12 = hours % 12 || 12;
            const meridiem = hours >= 12 ? 'pm' : 'am';
            const timeStr = h12 + ':' + mins + meridiem;
            const monthNames = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September',
                'October', 'November', 'December'
            ];
            const dateStr = now.getDate() + ' ' + monthNames[now.getMonth()] + ', ' + now.getFullYear();
            if (clockTime) clockTime.textContent = timeStr;
            if (clockDate) clockDate.textContent = dateStr;
            if (navClockTime) navClockTime.textContent = timeStr;
        }
        updateClock();
        setInterval(updateClock, 1000);

        const carouselItems = [
            { caption: 'Conversion design', title: 'Crafted to convert.' },
            { caption: 'Engineering', title: 'Built to scale.' },
            { caption: 'Brand systems', title: 'Designed to last.' }
        ];
        let carouselIndex = 0;
        const carouselCaption = document.getElementById('carousel-caption');
        const carouselTitle = document.getElementById('carousel-title');
        const carouselDots = document.getElementById('carousel-dots');

        function updateCarousel() {
            const item = carouselItems[carouselIndex];
            carouselCaption.textContent = item.caption;
            carouselTitle.textContent = item.title;
            const dots = carouselDots.querySelectorAll('.hero-card-dot');
            dots.forEach((d, i) => d.classList.toggle('active', i === carouselIndex));
        }
        window.advanceCarousel = function(step) {
            carouselIndex = (carouselIndex + step + carouselItems.length) % carouselItems.length;
            updateCarousel();
        };
        updateCarousel();

        const liquidCanvas = document.getElementById('liquid-canvas');
        const heroSection = document.getElementById('hero');
        const heroBaseImg = document.getElementById('hero-base-img');
        const brushRadius = 143;
        const decay = 0.016;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const fadeFrames = 120;
        let liquidCtx, coverCanvas, brushCanvas, radius, diameter;
        let points = [];
        let lastPoint = null;
        let idle = 0;
        let drawing = false;
        let liquidActive = false;
        let afterImage = null;

        function initLiquidReveal() {
            if (!liquidCanvas || !heroSection) return;
            const rect = heroSection.getBoundingClientRect();
            const w = rect.width;
            const h = rect.height;
            liquidCanvas.width = w * dpr;
            liquidCanvas.height = h * dpr;
            liquidCanvas.style.width = w + 'px';
            liquidCanvas.style.height = h + 'px';
            liquidCtx = liquidCanvas.getContext('2d');
            radius = brushRadius * dpr;
            diameter = Math.ceil(radius * 2);
            coverCanvas = document.createElement('canvas');
            coverCanvas.width = w * dpr;
            coverCanvas.height = h * dpr;
            brushCanvas = document.createElement('canvas');
            brushCanvas.width = diameter;
            brushCanvas.height = diameter;
            loadAfterImage(w, h);
            liquidActive = true;
        }

        function loadAfterImage(w, h) {
            afterImage = new Image();
            afterImage.crossOrigin = 'anonymous';
            afterImage.src =
                'https://api.getlayers.ai/storage/v1/object/public/public/assets/lumora-e8b711fc68/hero/before.jpg';
            afterImage.onload = () => {
                const coverCtx = coverCanvas.getContext('2d');
                const iw = afterImage.naturalWidth;
                const ih = afterImage.naturalHeight;
                const scale = Math.max(w * dpr / iw, h * dpr / ih);
                const sw = iw * scale;
                const sh = ih * scale;
                const sx = (w * dpr - sw) / 2;
                const sy = (h * dpr - sh) / 2;
                coverCtx.drawImage(afterImage, sx, sy, sw, sh);
            };
        }

        function resizeLiquid() {
            if (!liquidActive) return;
            const rect = heroSection.getBoundingClientRect();
            const w = rect.width;
            const h = rect.height;
            if (liquidCanvas.width !== w * dpr || liquidCanvas.height !== h * dpr) {
                liquidCanvas.width = w * dpr;
                liquidCanvas.height = h * dpr;
                liquidCanvas.style.width = w + 'px';
                liquidCanvas.style.height = h + 'px';
                liquidCtx = liquidCanvas.getContext('2d');
                radius = brushRadius * dpr;
                diameter = Math.ceil(radius * 2);
                if (coverCanvas) { coverCanvas.width = w * dpr;
                    coverCanvas.height = h * dpr; }
                brushCanvas.width = diameter;
                brushCanvas.height = diameter;
                if (afterImage && afterImage.complete) loadAfterImage(w, h);
            }
        }

        function stamp(x, y) {
            if (!liquidCtx || !coverCanvas || !brushCanvas) return;
            const bx = brushCanvas.getContext('2d');
            bx.clearRect(0, 0, diameter, diameter);
            bx.globalCompositeOperation = 'source-over';
            const grad = bx.createRadialGradient(radius, radius, 0, radius, radius, radius);
            grad.addColorStop(0, 'rgba(255,255,255,1)');
            grad.addColorStop(0.55, 'rgba(255,255,255,.82)');
            grad.addColorStop(1, 'rgba(255,255,255,0)');
            bx.fillStyle = grad;
            bx.fillRect(0, 0, diameter, diameter);
            bx.globalCompositeOperation = 'source-in';
            bx.drawImage(coverCanvas, x - radius, y - radius, diameter, diameter, 0, 0, diameter, diameter);
            liquidCtx.globalCompositeOperation = 'source-over';
            liquidCtx.drawImage(brushCanvas, x - radius, y - radius);
        }

        function liquidTick() {
            if (!liquidActive || !liquidCtx) return;
            if (points.length > 0) {
                idle = 0;
                drawing = true;
            } else {
                idle++;
                drawing = false;
                if (idle > fadeFrames) { requestAnimationFrame(liquidTick); return; }
            }
            const fadeVal = drawing ? decay : Math.min(decay + idle * 0.004, 0.5);
            liquidCtx.globalCompositeOperation = 'destination-out';
            liquidCtx.fillStyle = 'rgba(0,0,0,' + fadeVal + ')';
            liquidCtx.fillRect(0, 0, liquidCanvas.width, liquidCanvas.height);
            if (drawing && points.length > 0) {
                const pts = points.splice(0);
                for (const pt of pts) stamp(pt.x, pt.y);
            }
            if (idle >= fadeFrames) {
                liquidCtx.clearRect(0, 0, liquidCanvas.width, liquidCanvas.height);
            }
            requestAnimationFrame(liquidTick);
        }

        function getCanvasCoords(e) {
            const rect = heroSection.getBoundingClientRect();
            return { x: (e.clientX - rect.left) * dpr, y: (e.clientY - rect.top) * dpr };
        }

        function isInsideCanvas(e) {
            const rect = heroSection.getBoundingClientRect();
            return e.clientX >= rect.left - brushRadius && e.clientX <= rect.right + brushRadius && e.clientY >= rect
                .top - brushRadius && e.clientY <= rect.bottom + brushRadius;
        }

        window.addEventListener('pointermove', function(e) {
            if (!liquidActive || !introReady) return;
            if (!isInsideCanvas(e)) { lastPoint = null; return; }
            const pt = getCanvasCoords(e);
            if (lastPoint) {
                const dist = Math.hypot(pt.x - lastPoint.x, pt.y - lastPoint.y);
                const step = Math.max(radius * 0.3, 1);
                const n = Math.min(Math.ceil(dist / step), 60);
                for (let i = 1; i <= n; i++) {
                    const t = i / n;
                    points.push({ x: lastPoint.x + (pt.x - lastPoint.x) * t, y: lastPoint.y + (pt.y - lastPoint.y) * t });
                }
            } else {
                points.push(pt);
            }
            lastPoint = pt;
        });
        window.addEventListener('pointerleave', function() { lastPoint = null; });

        const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
        if (!reducedMotion.matches) {
            initLiquidReveal();
            requestAnimationFrame(liquidTick);
            const ro = new ResizeObserver(() => resizeLiquid());
            ro.observe(heroSection);
        }

        function setupTextReveals() {
            const lineObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && introReady) {
                        const el = entry.target;
                        el.querySelectorAll('.line-inner').forEach((span, i) => {
                            span.style.transitionDelay = (i * (el.dataset.lineStagger || 0)) + 'ms';
                        });
                        el.classList.add('revealed');
                        lineObserver.unobserve(el);
                    }
                });
            }, { threshold: 0.2 });

            document.querySelectorAll('.line-reveal').forEach(el => {
                const stagger = el.dataset.lineStagger || 0;
                el.dataset.lineStagger = stagger;
                lineObserver.observe(el);
            });

            const wordObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && introReady) {
                        const el = entry.target;
                        const text = el.textContent || '';
                        const words = text.trim().split(/\s+/);
                        el.textContent = '';
                        words.forEach((w, i) => {
                            const span = document.createElement('span');
                            span.className = 'word';
                            span.textContent = w;
                            span.style.transitionDelay = (i * 35) + 'ms';
                            el.appendChild(span);
                            if (i < words.length - 1) el.appendChild(document.createTextNode(' '));
                        });
                        requestAnimationFrame(() => el.classList.add('revealed'));
                        wordObserver.unobserve(el);
                    }
                });
            }, { threshold: 0.2 });

            const aboutH2 = document.getElementById('about-h2');
            if (aboutH2) wordObserver.observe(aboutH2);

            const entranceObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && introReady) {
                        const el = entry.target;
                        const delay = parseInt(el.getAttribute('data-entrance-delay') || '0');
                        setTimeout(() => el.classList.add('entrance-revealed'), delay);
                        entranceObserver.unobserve(el);
                    }
                });
            }, { threshold: 0.15 });

            document.querySelectorAll('.entrance-hidden').forEach(el => {
                if (!el.closest('#hero') || el.hasAttribute('data-entrance-delay')) {
                    entranceObserver.observe(el);
                }
            });

            document.querySelectorAll('#hero .entrance-hidden').forEach(el => {
                entranceObserver.observe(el);
            });
        }
        setupTextReveals();

        const statsPanel = document.getElementById('stats-panel');
        const statTargets = [150, 98, 12, 40];
        const statEls = [document.getElementById('stat-1'), document.getElementById('stat-2'), document.getElementById(
            'stat-3'), document.getElementById('stat-4')];
        let statsCounted = false;

        function updateStatsCount() {
            if (!statsPanel || statsCounted) return;
            const rect = statsPanel.getBoundingClientRect();
            const vh = window.innerHeight;
            const start = vh;
            const end = vh / 2;
            const progress = Math.max(0, Math.min(1, (start - rect.top) / (start - end)));
            if (progress > 0) {
                statTargets.forEach((target, i) => {
                    if (statEls[i]) statEls[i].textContent = Math.round(progress * target);
                });
            }
            if (progress >= 1) statsCounted = true;
        }

        lenis.on('scroll', () => {
            if (!statsCounted) updateStatsCount();
        });
        window.addEventListener('scroll', () => {
            if (!statsCounted) updateStatsCount();
        }, { passive: true });

        const navMenu = document.getElementById('nav-menu');

        window.openNavMenu = function() {
            navMenu.classList.add('open');
            stopScroll();
            document.addEventListener('keydown', handleNavEscape);
        };

        window.closeNavMenu = function() {
            navMenu.classList.remove('open');
            startScroll();
            document.removeEventListener('keydown', handleNavEscape);
        };

        function handleNavEscape(e) { if (e.key === 'Escape') closeNavMenu(); }

        window.navClick = function(target) {
            closeNavMenu();
            if (target === 'contact') {
                setTimeout(openRequestModal, 400);
            } else {
                setTimeout(() => scrollToSection(target), 400);
            }
        };

        const requestModal = document.getElementById('request-modal');
        const modalFormState = document.getElementById('modal-form-state');
        const modalSuccessState = document.getElementById('modal-success-state');
        const modalForm = document.getElementById('modal-form');
        const modalSubmitBtn = document.getElementById('modal-submit-btn');

        window.openRequestModal = function() {
            modalFormState.style.display = 'block';
            modalSuccessState.classList.remove('show');
            modalForm.reset();
            modalSubmitBtn.innerHTML =
                'Send request <span class="arrow-badge arrow-up-right"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>';
            requestModal.classList.add('open');
            stopScroll();
            document.addEventListener('keydown', handleModalEscape);
        };

        window.closeRequestModal = function() {
            requestModal.classList.remove('open');
            startScroll();
            document.removeEventListener('keydown', handleModalEscape);
            setTimeout(() => {
                modalFormState.style.display = 'block';
                modalSuccessState.classList.remove('show');
                modalForm.reset();
            }, 300);
        };

        function handleModalEscape(e) { if (e.key === 'Escape') closeRequestModal(); }

        requestModal.addEventListener('click', function(e) { if (e.target === requestModal) closeRequestModal(); });

        window.handleModalSubmit = function(e) {
            e.preventDefault();
            modalSubmitBtn.innerHTML = 'Sending…';
            setTimeout(() => {
                modalFormState.style.display = 'none';
                modalSuccessState.classList.add('show');
                modalSubmitBtn.innerHTML =
                    'Send request <span class="arrow-badge arrow-up-right"><svg width="1em" height="1em" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7M8 7h9v9"/></svg></span>';
            }, 800);
        };

        console.log('ENCODE — ready.');
    </script>
</body>
</html>
