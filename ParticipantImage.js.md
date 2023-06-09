1.    import React from 'react';
2.    import styles from './ParticipantImages.module.css';
3.    import useBaseUrl from '@docusaurus/useBaseUrl';
4.    
5.    import { Carousel } from 'react-responsive-carousel';
6.    import "react-responsive-carousel/lib/styles/carousel.min.css";
7.    
8.    const ImageList = [
9.      {
10.       img: '/img/c4gt22participants.jpeg',
11.       title: 'C4GT - 2022 participants',
12.     },
13.     {
14.       img: '/img/c4gt23participants.jpeg',
15.       title: 'C4GT - 2022 participants',
16.     } 
17.   ];
18.
19.   export default function ParticipantImages() {
20.     return (
21.      <section className={styles.imageCarousel}>
22.        <div>
23.          <p className={`hero__subtitle ${styles.subTitle}`}>
24.            Meet our participants
25.          </p>
26.        </div>
27.        <div>
28.          <Carousel showArrows={true} ariaLabel='Images of participants'
29.            autoPlay={true} interval='6000' infiniteLoop={true}>
30.            {ImageList.map((props, idx) => (
31.              <div key={idx}>
32.                <img src={useBaseUrl(props.img)} />
33.                <p className={styles.imageCarouselCaption}>{props.title}</p>
34.              </div>
35.            ))}
36.          </Carousel>
37.        </div>
38.      </section>
39.    );
40.  }
