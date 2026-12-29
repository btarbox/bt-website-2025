<template>
  <div class="dizme_tm_section" id="testimonials">
    <div class="dizme_tm_testimonials">
      <div class="dizme_tm_main_title" data-align="center">
        <span>Testimonials</span>
        <h3>What My Clients & Colleagues Say</h3>
        <p>
          Hear directly from those who've benefited from my expertise in AWS solutions, commitment to diversity advocacy, and nurturing mentorship.
        </p>
      </div>
      <div class="list_wrapper">
        <div class="total">
          <div class="in">
            <swiper
              :pagination="{ clickable: true, el: '.owl-dots' }"
              :modules="modules"
              class="owl-carousel owl-theme"
            >

              <swiper-slide>
                <div class="icon" v-html="testimonialIcon"></div>
                <div class="text">
                  <p>
It's not every day you get to chat with an AWS Community Hero, Alexa Champion, and industry innovator all in one person! Thank you Brian Tarbox for stopping by our AI Agent Security Arena booth at AWS re:inforce 2025 and diving deep into the OWASP Top 10 for Large Language Models. 

Our conversation exploring how AWS security services can effectively mitigate emerging LLM threats was the highlight of the event. Brian's unique perspective, backed by his 10 patents and extensive speaking experience, brought fresh insights to this critical security domain.

Visitors to our AI Agent Security Arena experienced our interactive game, which challenges players to defend AI systems using appropriate AWS security services. The game's tiered difficulty levels made security concepts accessible to everyone from beginners to security pros.

The enthusiasm from attendees like Brian validates our approach of making complex security concepts tangible and engaging through gamification.
                  </p>
                </div>
                <div class="short">
                  <div class="image">
                    <img
                      class="main"
                      src="/img/testimonials/ChiragOswal.png"
                    />
                  </div>
                  <div class="detail">
                    <h3>Chirag Oswal</h3>
                    <span>Solutions Architect, AWS</span>
                  </div>
                </div>
              </swiper-slide>

              <swiper-slide>
                <div class="icon" v-html="testimonialIcon"></div>
                <div class="text">
                  <p>
Brian is an amazing AWS Hero with 10 US patents and many, many years of experience in tech. Those are impressive credentials, to say the least, but they only tell part of his story. What sets him apart is how generously he shares all of it. And I mean all of it.

I've had the honor of working alongside Brian for several years now, and he has had a real impact on my growth in the tech field. He's been a true one-on-one support system: my study buddy for AWS exams, a thoughtful career advisor, and a friend. He never just hands me an answer. He helps me understand why, because he cares about where I'm headed in the long run. And he shows up consistently, in the everyday ways not everyone takes the time for.

His depth of experience is a gift to anyone who works with him. His stories from different eras of the industry, and the lessons that still apply, have helped me frame challenges with more clarity and confidence. He's a natural problem solver who meets complexity with curiosity and lots of energy.

Brian is also a bridge between community, technology, and people. He represents the teams he belongs to authentically and credibly, and opens doors in ways that aren't always visible but matter enormously. His blog posts are grounded in real-world experience, and he writes them to be helpful and lift others up, not to put himself in the spotlight.

Then there's the impact he has on culture. Brian sees every effort as a team effort. Whenever I've given him a high five for something he's done, he has stepped back and credited the broader team. Always. Through his close involvement with employee resource groups, especially around neurodiversity, he creates space for people to be seen, supported, and understood.

He also reminds leadership, professionally and unapologetically, to put people first. He advocates for colleagues as humans rather than resources, and for their well-being, inclusion, and voices. He doesn't wait for permission to do the right thing. He just does it, and I wholeheartedly admire him for it.

Brian leads with integrity, curiosity, and care. He empowers people, shares knowledge freely, and takes action when something truly matters. His influence is far broader than you might first realize, both technically and culturally.

If you have the opportunity to work with Brian, learn from him, collaborate on a project with him, or simply hear one of his stories... take it.
                  </p>
                </div>
                <div class="short">
                  <div class="image">
                    <img
                      class="main"
                      src="/img/testimonials/ChiragOswal.png"
                    />
                  </div>
                  <div class="detail">
                    <h3>Dianna Cameron</h3>
                    <span>Cloud Software Architect, AWS</span>
                  </div>
                </div>
              </swiper-slide>
              <swiper-slide>
                <div class="icon" v-html="testimonialIcon"></div>
                <div class="text">
                  <p>
                    Brian joined Foundation Medicine on the CloudOps team as a Cloud Architect. I had known Brian from the Boston-area AWS professionals group, and his knowledge of all things AWS was astounding and felt like a great fit. He definitely can speak AWS and do as he says. His ability to adapt to change, which is a constant in architecture these days as technology advances, is unparalleled. He's professional but also has a sharp wit that works well with me as a colleague.
                  </p>
                </div>
                <div class="short">
                  <div class="image">
                    <img
                      class="main"
                      src="/img/testimonials/eric-haberman.jpeg"
                    />
                  </div>
                  <div class="detail">
                    <h3>Erich Haberman</h3>
                    <span>Architect II, Foundation Medicine</span>
                  </div>
                </div>
              </swiper-slide>
              <swiper-slide>
                <div class="icon" v-html="testimonialIcon"></div>
                <div class="text">
                  <p>
                    As the owner of the AWS Developer Podcast, I had the pleasure of interviewing Brian directly, and I can attest to his exceptional qualities. He is not only knowledgeable, but he also possesses an extraordinary talent for communicating difficult concepts with ease, which is a rare and valuable skill. I highly recommend Brian for any role or project that requires a kindhearted, intelligent, and dedicated individual. He is truly a remarkable person who has the potential to make a significant positive impact on any team or organization.
                  </p>
                </div>
                <div class="short">
                  <div class="image">
                    <img
                      class="main"
                      src="/img/testimonials/dave-isbitski.jpeg"
                    />
                  </div>
                  <div class="detail">
                    <h3>Dave Isbitski</h3>
                    <span>Principal Developer Advocate, Amazon Web Services</span>
                  </div>
                </div>
              </swiper-slide>
              <swiper-slide>
                <div class="icon" v-html="testimonialIcon"></div>
                <div class="text">
                  <p>
                    Brian joined my cloud team as a one of the first Architects into a newly formed 
                    practice, as a direct report. Said simply, his in-depth knowledge of AWS services 
                    and functions is incredible. Brian is an active AWS Community Hero, speaker, and 
                    participant, who can talk the talk but also get in and do the work. Yet, Brian 
                    carries with him a uniqueness in the realm of architecture – he is thoughtful, 
                    communicative, and inclusive. He has led the charge at FMI on moving from 
                    CloudFormation to Terraform, helping to train our engineers and devops staff. 
                    He’s been instrumental in helping to define MVP state of many global initiatives 
                    at scale within the organization and can recognize gaps, document reason, and 
                    present viable solutions. Brian’s thoughtfulness leads the way in the work he does 
                    as a valued member of the team.
                  </p>
                </div>
                <div class="short">
                  <div class="image">
                    <img
                      class="main"
                      src="/img/testimonials/daniel-gerow.jpeg"
                    />
                  </div>
                  <div class="detail">
                    <h3>Daniel Gerow</h3>
                    <span>VP Cloud Platform & Production Engineering, Collibra</span>
                  </div>
                </div>
              </swiper-slide>
            </swiper>
            <div class="owl-dots"></div>
          </div>
          <div class="left_details">
            <!-- <div
              class="det_image one wow fadeIn"
              data-wow-duration="1s"
              data-img-url="/img/testimonials/2.jpg"
            ></div>
            <div
              class="det_image two wow fadeIn"
              data-wow-duration="1s"
              data-wow-delay="0.2s"
              data-img-url="/img/testimonials/1.jpg"
            ></div>
            <div
              class="det_image three wow fadeIn"
              data-wow-duration="1s"
              data-wow-delay="0.4s"
              data-img-url="/img/testimonials/3.jpg"
            ></div>
            <div
              class="det_image four wow fadeIn"
              data-wow-duration="1s"
              data-wow-delay="0.6s"
              data-img-url="/img/testimonials/4.jpg"
            ></div> -->
            <!-- <span class="circle green animPulse"></span>
            <span class="circle yellow animPulse"></span>
            <span class="circle border animPulse"></span> -->
          </div>
          <div class="right_details">
            <!-- <div
              class="det_image one wow fadeIn"
              data-wow-duration="1s"
              data-img-url="/img/testimonials/5.jpg"
            ></div>
            <div
              class="det_image two wow fadeIn"
              data-wow-duration="1s"
              data-wow-delay="0.2s"
              data-img-url="/img/testimonials/6.jpg"
            ></div>
            <div
              class="det_image three wow fadeIn"
              data-wow-duration="1s"
              data-wow-delay="0.4s"
              data-img-url="/img/testimonials/7.jpg"
            ></div> -->
            <!-- <span class="circle yellow animPulse"></span>
            <span class="circle purple animPulse"></span>
            <span class="circle border animPulse"></span> -->
          </div>
        </div>
      </div>
      <div class="brush_1 wow fadeInRight" data-wow-duration="1s">
        <img src="/img/brushes/testimonials/1.png" alt="" />
      </div>
    </div>
  </div>
</template>

<script>
import { testimonialIcon } from "@/svg";
import { Pagination } from "swiper";
import { Swiper, SwiperSlide } from "vue-awesome-swiper";
export default {
  name: "TestimonialsComponent",
  components: {
    Swiper,
    SwiperSlide,
  },
  data() {
    return {
      testimonialIcon,
    };
  },
  setup() {
    return {
      modules: [Pagination],
    };
  },
};
</script>
