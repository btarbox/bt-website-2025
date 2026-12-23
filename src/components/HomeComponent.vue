<template>
  <div class="dizme_tm_section" id="home">
    <div class="dizme_tm_hero">
      <div
        class="background"
        :data-img-url="`/img/slider/${dark ? 2 : 1}.jpg`"
      ></div>
      <div class="container">
        <div class="content">
          <div class="details">
            <div class="hello">
              <h3 class="orangeText">Hello, I'm</h3>
            </div>
            <div class="name">
              <h3>Brian Tarbox</h3>
            </div>
            <div class="job">
              <p>
                Experienced <span class="orangeText">Innovation Architect</span> and
                <span class="orangeText">AWS Expert</span>
              </p>
            </div>
            <div class="text">
              <p>
Software development has been my craft for four decades. Ten years ago, AWS became my focus, and that focus has grown into deep expertise: I now architect and implement cloud solutions at an expert level, recognized across the field.
              </p>
            </div>
            <div class="button">
              <div class="dizme_tm_button">
                <a class="anchor" href="#about"><span>About Me</span></a>
              </div>
              <div class="social">
                <ul>
                  <li>
                    <a href="#"><i class="icon-facebook-1"></i></a>
                  </li>
                  <li>
                    <a href="#"><i class="icon-twitter-1"></i></a>
                  </li>
                  <li>
                    <a href="#"><i class="icon-linkedin-1"></i></a>
                  </li>
                  <li>
                    <a href="#"><i class="icon-behance"></i></a>
                  </li>
                </ul>
              </div>
            </div>
          </div>
          <div class="avatar">
            <div class="image">
              <!-- <img src="/img/slider/avatar.png" alt="" width="390px"
                height="390px" /> -->
              <!-- Rotating-head movie in place of the profile photo.
                   Falls back to the photo if no video path is set. -->
              <video
                v-if="mediaVideo"
                class="profilePictureHero heroVideo"
                :src="mediaVideo"
                :poster="mediaVideoPoster || '/img/slider/profile.png'"
                autoplay
                loop
                muted
                playsinline
                preload="auto"
              ></video>
              <img
                v-else
                class="profilePictureHero"
                src="/img/slider/profile.png"
                alt=""
              />
              <img
                class="skills foo anim_moveBottom"
                src='/img/badges/aws-ambassador.png' alt=""/>
              <img
                class="skills illustrator anim_moveBottom"
                src='/img/badges/AlexaChampions.png' alt=""/>
              <img
                class="skills photoshop anim_moveBottom"
                src='/img/badges/AWSHeroes.png'/>
              <img
                class="skills figma anim_moveBottom"
                src='/img/badges/ClaudeArchEarlyAdopter.jpg'/>
            </div>
          </div>
        </div>

        <!-- Media row: the movie now lives in the avatar spot above,
             so this row shows just the image. -->
        <div class="hero_media" :class="{ dark: dark }">
          <div class="hero_media_row">
            <div class="hero_media_item">
              <div class="hero_media_frame" :class="{ 'is-image': mediaImage }">
                <img v-if="mediaImage" :src="mediaImage" :alt="mediaImageAlt" />
                <div v-else class="hero_media_placeholder">
                  <span class="hero_media_icon">&#9635;</span>
                  <span>Image placeholder</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="dizme_tm_down">
        <a class="anchor" href="#process" v-html="dark ? mouseDark : mouse">
        </a>
      </div>
    </div>
  </div>
</template>

<script>
import { figma, mouse, mouseDark, ps } from "../svg";
export default {
  name: "HomeComponent",
  data() {
    return {
      ps, figma, mouse, mouseDark,
      AlexaChampion: '/img/badges/AlexaChampions.png',
      // Set these to real paths (e.g. '/video/intro.mp4', '/img/media/photo.jpg')
      // and the placeholders are swapped for the actual media.
      mediaVideo: '/img/briantarbox.mp4',
      mediaVideoPoster: '',
      mediaImage: '/img/HeroSphere.jpg',
      mediaImageAlt: '',
    };
  },
  props: {
    dark: { type: Boolean },
  },
};
</script>

<style scoped>
/* Let the hero grow to fit its content instead of a fixed 100vh,
   so the media row sits on the first screen instead of below it. */
.dizme_tm_hero {
  height: auto;
  min-height: 100vh;
}
.dizme_tm_hero .content {
  height: auto;
  padding-top: 130px; /* clears the fixed header; adjust if needed */
}

.hero_media {
  position: relative;
  z-index: 2;
  width: 100%;
  padding: 30px 0 90px; /* bottom room for the scroll-mouse icon */
}
/* Movie in the avatar spot, with the badges floating above it */
.avatar .image {
  position: relative;
}
.avatar .image .heroVideo {
  position: relative;
  z-index: 1;
  display: block;
  width: 100%;
  height: auto;
  max-height: none;
  /* If anything crops the video, keep the top (the face) in view */
  object-fit: cover;
  object-position: center top;
}
.avatar .image .skills {
  z-index: 3;
}
/* Claude Architect badge: raise it so it no longer hangs below the movie.
   Bigger number = higher. */
.avatar .image .skills.figma {
  top: auto;
  bottom: 20px;
}

.hero_media_row {
  display: flex;
  justify-content: center;
  gap: 30px;
}
.hero_media_item {
  flex: 0 1 50%;
  min-width: 0;
}
.hero_media_frame {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  border-radius: 10px;
  overflow: hidden;
  background: #f3f3f3;
}
.hero_media.dark .hero_media_frame {
  background: #2a2a2a;
}
.hero_media_frame video,
.hero_media_frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
/* Show the whole image, uncropped, at its natural shape */
.hero_media_frame.is-image {
  aspect-ratio: auto;
}
.hero_media_frame.is-image img {
  height: auto;
}
.hero_media_placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  border: 2px dashed #c4c4c4;
  border-radius: 10px;
  color: #888;
  font-size: 16px;
}
.hero_media.dark .hero_media_placeholder {
  border-color: #555;
  color: #aaa;
}
.hero_media_icon {
  font-size: 40px;
  line-height: 1;
}
@media (max-width: 768px) {
  .hero_media_row {
    flex-direction: column;
  }
}
</style>
